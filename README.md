# 📱 Converter — Application Android

analyste : Youssra Norddine

> Application Android simple pour convertir les **températures** (°C ↔ °F) et les **distances** (KM ↔ Miles), avec deux onglets, un menu Quitter et une confirmation à la pression du bouton Retour.

---

## ✨ Fonctionnalités

| Fonctionnalité | Description |
|---|---|
| 🌡️ Onglet **C ↔ F** | Conversion entre Celsius et Fahrenheit |
| 📏 Onglet **KM ↔ Miles** | Conversion entre kilomètres et miles |
| 🚪 Menu **Quitter** | Option dans la barre d'outils pour fermer l'application |
| 🔙 Touche **Retour** | Affiche une confirmation avant de quitter |

---

## 📐 Formules de conversion

```
°C → °F : (C × 9/5) + 32
°F → °C : (F − 32) × 5/9

KM → Miles : KM × 0.621371
Miles → KM : Miles × 1.60934
```

---

## 🗂️ Structure du projet

```
app/src/main/
├── java/com/example/converter/
│   ├── MainActivity.java          # Activité principale (onglets + menu + retour)
│   ├── TemperatureFragment.java   # Fragment de conversion C ↔ F
│   └── DistanceFragment.java      # Fragment de conversion KM ↔ Miles
│
└── res/
    ├── layout/
    │   ├── activity_main.xml      # Layout principal (Toolbar + TabLayout + ViewPager2)
    │   ├── fragment_temperature.xml
    │   └── fragment_distance.xml
    └── menu/
        └── main_menu.xml          # Menu Quitter
```

---

## ⚙️ Technologies utilisées

- **Java** — Langage principal
- **ViewPager2** — Navigation entre les onglets
- **TabLayout** — Interface d'onglets Material Design
- **Fragment** — Chaque onglet est un fragment distinct
- **AlertDialog** — Boîte de dialogue de confirmation
- **OnBackPressedDispatcher** — Gestion moderne du bouton Retour

---

## 📦 Dépendances (`build.gradle`)

```groovy
dependencies {
    implementation(libs.appcompat)
    implementation(libs.material)
    implementation(libs.activity)
    implementation(libs.constraintlayout)

    // ViewPager2 pour la navigation par onglets
    implementation("androidx.viewpager2:viewpager2:1.0.0")

    testImplementation(libs.junit)
    androidTestImplementation(libs.ext.junit)
    androidTestImplementation(libs.espresso.core)
}
```

---

## 🚀 Installation et exécution

1. **Cloner** le dépôt :
   ```bash
git clone https://github.com/VOTRE_USERNAME/converter-android.git
```
2. **Ouvrir** le projet dans Android Studio
3. **Synchroniser** Gradle (`File → Sync Project with Gradle Files`)
4. **Lancer** sur un émulateur ou un appareil physique (API 21+)

---

## 📸 Aperçu

| Onglet Température | Onglet Distance | Menu Quitter |
|---|---|---|
| *(capture d'écran)* | *(capture d'écran)* | *(capture d'écran)* |

> 💡 Remplacez ces éléments par vos propres captures d'écran.

---

## 🐛 Problèmes connus et solutions

### `onBackPressed` déprécié
> **Erreur :** `onBackPressed is no longer called for back gestures`

**Solution :** Utiliser `OnBackPressedDispatcher` :

```java
getOnBackPressedDispatcher().addCallback(this, new OnBackPressedCallback(true) {
    @Override
    public void handleOnBackPressed() {
        showQuitDialog();
    }
});
```

---
