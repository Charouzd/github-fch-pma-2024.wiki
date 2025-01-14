# Podrobný postup vývoje aplikace
## O čem aplikace vlastně je?
Každý se těší na Vánoce a taky téměř každý pociťuje před Vánoční stres a zmatení. Většina lidí nestíhá péct cukrový, nakoupit dárky, sehnat kapra, uklidit a jsou z toho ve stresu na druhou stranu jsou tu studenti a děti co mají už několikátý den volno a vlastně ani neví co je za den. Přesně proto je tu tahle aplikace. ukáže člověku kolik mu zbývá do Vánoc a ještě mu k tomu zahraje písničky na uklidněnou(podle kategorizovaného výběru)

## 1. Založení nové aplikace a nastavení Gradle

### Nastavení `build.gradle` souboru

Aplikace byla založena v Android Studiu s následujícími klíčovými nastaveními v `build.gradle` souborech:

#### `build.gradle (Module: app)`
```gradle
android {
    compileSdk = 35

    defaultConfig {
        applicationId "com.example.myapp"
        minSdk = 21
        targetSdk = 35
        versionCode = 1
        versionName "1.0"
    }

    viewBinding{
        enable = true
    }
}

dependencies {

    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.appcompat)
    implementation(libs.material)
    implementation(libs.androidx.activity)
    implementation(libs.androidx.constraintlayout)
    testImplementation(libs.junit)
    androidTestImplementation(libs.androidx.junit)
    androidTestImplementation(libs.androidx.espresso.core)
    implementation("androidx.fragment:fragment-ktx:1.6.1")

}
```

### Klíčové závislosti
- `viewBinding` byl aktivován pro jednodušší práci s XML layouty.
- `compileSdk` a `targetSdk` nastaveny na verzi 35.
-`Dependencies` rozšířeny o `Fragmenty` nastaveny na verzi 1.6.1.

## 2. Vytvoření layoutu hlavní aplikace a ovládání pomocí ImageButtonu

Hlavní aktivita obsahuje základní navigaci mezi fragmenty. Layout hlavní aktivity byl definován v `res/layout/activity_main.xml`. S využitím constrainedlayoutu a frameLayoutu je zařízené, že aplikace je zobrazitelná na všech zařízeních

### `activity_main.xml`
```xml
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:background="@color/white"
    android:layout_width="match_parent"
    android:padding="15dp"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <Button
        android:id="@+id/koledy"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Koledy"
        android:textSize="18sp"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="@+id/modern" />

    <Button
        android:id="@+id/modern"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Umělé"
        android:textSize="18sp"
        app:layout_constraintEnd_toStartOf="@+id/mix"
        app:layout_constraintHorizontal_bias="0.586"
        app:layout_constraintStart_toEndOf="@+id/koledy"
        app:layout_constraintTop_toBottomOf="@+id/textView" />

    <Button
        android:id="@+id/mix"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Vánoční mix"
        android:textSize="18sp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="@+id/modern" />

    <FrameLayout
        android:id="@+id/musicPlayer"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/modern">

    </FrameLayout>

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textColor="@color/black"
        android:textSize="30sp"
        android:textAlignment="center"
        android:gravity="center"
        android:layout_marginBottom="10dp"
        android:layout_marginTop="10dp"
        android:textStyle="bold"
        android:text="Vánoční přehrávač písniček"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```


### Ovládání tlačítek
Pro přechody mezi fragmenty slouží navigační menu složené ze 3 ImageButtonu. Ty přepínají mezi 4 fragmenty
Jednotlivé fragmenty jsou vole pomocí listenrů `ViewBinding`, které volají obslužné funkce

```kotlin
 // Nastavení výchozího fragmentu - Intro
        if (savedInstanceState == null) {
            openFragment(Intro())
        }

        // Nastavení listenerů pro tlačítka
        binding.koledy.setOnClickListener {
            openFragment(Koledy())
        }

        binding.modern.setOnClickListener {
            openFragment(Moderni())
        }

        binding.mix.setOnClickListener {
            openFragment(Mix())
        }
    }

    // Funkce pro výměnu fragmentů
    private fun openFragment(fragment: Fragment) {
        supportFragmentManager.beginTransaction()
            .replace(R.id.musicPlayer, fragment) // FrameLayout v XML slouží jako kontejner
            .addToBackStack(null) // Umožňuje navigaci zpět
            .commit()
    }```

## 3. Vytvoření čtyř fragmentů

Fragmenty byly definovány v `res/layout` a jejich třídy v `com.example.myapp015_vanocniaplikace.fragments`:
- `IntroFragment` (Úvodní obrazovka)
- `KoledyFragment` (Přehrávač koled)
- `UmeleKoledyFragment` (Moderní koledy)
- `MixPisnicekFragment` (Mix všech písniček)

Každý fragment obsahuje layout XML a odpovídající třídu, která obsluhuje jeho prvky layoutu, tak by nedošlo ke zmatení. Kod je členěn do funcí, které jsou následně volány listenery.
Například:

### `IntroFragment`
#### `intro_fragment.xml`
```kotlin
class Moderni : Fragment(R.layout.fragment_moderni) {

    private var _binding: FragmentModerniBinding? = null
    private val binding get() = _binding!!

    private var mediaPlayer: MediaPlayer? = null
    private var currentSongIndex = 0
    private var currentPosition = 0 // Store the current position of the song

    // Seznam skladeb
    private val songs = mutableListOf<String>()

    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        _binding = FragmentModerniBinding.inflate(inflater, container, false)
        return binding.root
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        // Načteme soubory z raw složky
        loadSongsFromRaw()

        setupButtons()
        updateNowPlayingText()
    }
private fun setupButtons(){...}
private fun loadSongsFromRaw(){...}
private fun formatSongName(songName: String): String{...}
private fun playCurrentSong(){...}
private fun stopCurrentSong(){...}
private fun playNextSong(){...}
private fun playPreviousSong(){...}
private fun updateNowPlayingText(){...}
```
## Jak funguje přehrávání hudby
Hudba je přehrávána pomocí třídy **MediaPlayer**. Hlavní problém při implementaci spočíval v dynamickém načítání obsahu složky **res/raw** a správné filtraci písniček.

### Načítání obsahu složky raw
Používá se reflexe třídy, která iteruje přes deklarované položky v třídě **R.raw**. Každý název souboru je zkontrolován a filtrován podle fragmentu.

#### Kód pro načítání a přehrávání
```kotlin
private fun loadSongsFromRaw() {
    try {
        val files = R.raw::class.java.declaredFields
        files.forEach { field ->
            val songName = field.name
            if (!songName.contains("___")) {
                songs.add(songName)
            }
        }
    } catch (e: Exception) {
        Log.e("KoledyFragment", "Chyba při načítání souborů: \${e.message}")
    }
}
```


### Filtrování názvů písniček

Při práci s hudebními soubory v aplikaci bylo nutné zajistit správné filtrování a formátování názvů písniček. Každý fragment měl různé požadavky na zobrazení názvů, což vyžadovalo specifické přístupy k jejich úpravě. Nejprve bylo nutné načíst názvy všech souborů ve složce **raw**. To bylo realizováno pomocí reflexe, která umožnila iteraci přes jednotlivé položky definované ve třídě **R.raw**.

#### Kód pro načítání a filtrování názvů
```kotlin
private fun loadSongsFromRaw() {
    try {
        val files = R.raw::class.java.declaredFields
        files.forEach { field ->
            val songName = field.name
            if (!songName.contains("___")) { // Filtrování souborů s dělítkem "___"
                songs.add(songName)
            }
        }
    } catch (e: Exception) {
        Log.e("KoledyFragment", "Chyba při načítání souborů: \${e.message}")
    }
}
```
Proto aby se názvy dali číst vůbec bylo jasné co si člověk zrovna pouští bylo potřeba udělat dekorátor ve formě která je dostatečně robustní nato, aby při špatném souboru nespadla. nelký problém také předstsvuje způsob práce práce se soubory v adresáři res i mimo něj. překlad do javy totiž dělá i ze snadných úkolů měrně složité. nakonec se dalo použít následující
```kotlin
private fun formatSongName(songName: String): String {
        // Rozdělení názvu podle "___"
        val parts = songName.split("___")

        if (parts.size == 2) {
            // První část - nahradí _ za mezery a nastaví první písmeno každého slova na velké
            val firstPart = parts[0]
                .replace('_', ' ')  // Nahrazení _ za mezery
                .split(" ")  // Rozdělení textu podle mezer
                .joinToString(" ") { it.replaceFirstChar { char -> char.uppercase() } }  // Každé slovo začne velkým písmenem

            // Druhá část - nahradí _ za mezery a pouze první slovo dostane velké písmeno
            val secondPart = parts[1]
                .replace('_', ' ')  // Nahrazení _ za mezery
                .split(" ")
                .joinToString(" ") { word ->
                    if (word == word.lowercase()) {
                        word.replaceFirstChar { char -> char.uppercase() }  // Pouze první slovo dostane velké písmeno
                    } else {
                        word
                    }
                }

            // Spojení obou částí
            return "$secondPart\nOd: $firstPart"
        } else {
            // Pokud neexistuje "___", použije základní zpracování
            return songName.replace('_', ' ')  // Nahradí _ za mezery
                .split(" ")
                .joinToString(" ") { it.replaceFirstChar { char -> char.uppercase() } }  // Každé slovo začne velkým písmenem
        }
    }private fun formatSongName(songName: String): String {
        // Rozdělení názvu podle "___"
        val parts = songName.split("___")

        if (parts.size == 2) {
            // První část - nahradí _ za mezery a nastaví první písmeno každého slova na velké
            val firstPart = parts[0]
                .replace('_', ' ')  // Nahrazení _ za mezery
                .split(" ")  // Rozdělení textu podle mezer
                .joinToString(" ") { it.replaceFirstChar { char -> char.uppercase() } }  // Každé slovo začne velkým písmenem

            // Druhá část - nahradí _ za mezery a pouze první slovo dostane velké písmeno
            val secondPart = parts[1]
                .replace('_', ' ')  // Nahrazení _ za mezery
                .split(" ")
                .joinToString(" ") { word ->
                    if (word == word.lowercase()) {
                        word.replaceFirstChar { char -> char.uppercase() }  // Pouze první slovo dostane velké písmeno
                    } else {
                        word
                    }
                }

            // Spojení obou částí
            return "$secondPart\nOd: $firstPart"
        } else {
            // Pokud neexistuje "___", použije základní zpracování
            return songName.replace('_', ' ')  // Nahradí _ za mezery
                .split(" ")
                .joinToString(" ") { it.replaceFirstChar { char -> char.uppercase() } }  // Každé slovo začne velkým písmenem
        }
    }```
