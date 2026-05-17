# Manipulation-Dynamique-des-Fragments-avec-FragmentManager-et-FragmentTransaction
Objectif général
Apprendre à :
Créer et utiliser des fragments dynamiques dans une activité.
Naviguer entre plusieurs fragments avec FragmentManager.
Gérer les événements et états dans les fragments (clics, SeekBar, etc.).
Comprendre le cycle de vie d’un fragment.

<img width="327" height="725" alt="image" src="https://github.com/user-attachments/assets/1d0d4333-5024-4b66-96b5-9f082da337ff" />

📋 Description
Application Android développée dans le cadre d'un lab pédagogique sur les Fragments.
Elle illustre la navigation dynamique entre fragments via FragmentManager et FragmentTransaction.

⚙️ Configuration du projet
ParamètreValeurNom du projetFragmentsLabLangageJavaTemplateEmpty Views ActivityMin SDKAPI 24 (Android 7.0)

🗂️ Structure du projet
FragmentsLab/
├── app/src/main/
│   ├── java/com/example/fragmentslab/
│   │   ├── MainActivity.java
│   │   ├── FragmentOne.java
│   │   └── FragmentTwo.java
│   └── res/layout/
│       ├── activity_main.xml
│       ├── fragment_one.xml
│       └── fragment_two.xml

🖼️ Interface principale — activity_main.xml
Le layout principal contient :

Une barre de boutons horizontale pour naviguer entre les fragments
Un FrameLayout servant de conteneur dynamique pour afficher les fragments

xml<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">

        <Button
            android:id="@+id/btnFragment1"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Fragment 1" />

        <Button
            android:id="@+id/btnFragment2"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Fragment 2" />
    </LinearLayout>

    <FrameLayout
        android:id="@+id/fragment_container"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1" />
</LinearLayout>

🎮 Contrôleur principal — MainActivity.java
MainActivity gère le chargement et le remplacement des fragments via une méthode générique replaceFragment().
javapackage com.example.fragmentslab;

import androidx.appcompat.app.AppCompatActivity;
import androidx.fragment.app.Fragment;
import androidx.fragment.app.FragmentManager;
import androidx.fragment.app.FragmentTransaction;
import android.os.Bundle;
import android.widget.Button;

public class MainActivity extends AppCompatActivity {

    private Button btn1, btn2;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        btn1 = findViewById(R.id.btnFragment1);
        btn2 = findViewById(R.id.btnFragment2);

        if (savedInstanceState == null) {
            replaceFragment(new FragmentOne(), false);
        }

        btn1.setOnClickListener(v -> replaceFragment(new FragmentOne(), true));
        btn2.setOnClickListener(v -> replaceFragment(new FragmentTwo(), true));
    }

    private void replaceFragment(Fragment fragment, boolean addToBackStack) {
        FragmentManager fm = getSupportFragmentManager();
        FragmentTransaction ft = fm.beginTransaction()
                .setReorderingAllowed(true)
                .replace(R.id.fragment_container, fragment);

        if (addToBackStack) {
            ft.addToBackStack(null);
        }

        ft.commit();
    }
}
Points clés

getSupportFragmentManager() → gère les fragments dans les activités AppCompat
replace() → remplace le contenu du conteneur par un nouveau fragment
addToBackStack() → mémorise la transaction pour permettre le retour arrière
commit() → applique la transaction
Sans addToBackStack, le fragment précédent est détruit et on ne peut plus y revenir


🔍 Cycle de vie — Debug Logcat
Méthodes ajoutées dans FragmentOne pour observer le cycle de vie :
java@Override
public void onResume() {
    super.onResume();
    android.util.Log.d("FragmentOne", "onResume()");
}

@Override
public void onPause() {
    super.onPause();
    android.util.Log.d("FragmentOne", "onPause()");
}

Observer la console Logcat pour voir quand le fragment s'affiche et se met en pause.


