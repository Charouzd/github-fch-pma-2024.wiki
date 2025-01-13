
# Možnosti a principy ukládání dat pro Android aplikace

V Androidu existuje několik možností ukládání dat, které lze využít v závislosti na typu dat a požadavcích aplikace. Zde je přehled nejběžnějších metod ukládání dat, jejich principů a příkladů použití.

---

## 1. SharedPreferences

### Popis
SharedPreferences je vhodný pro ukládání jednoduchých klíč-hodnota párů, například uživatelských nastavení nebo stavů přepínačů. Data jsou uložena ve formátu XML a jsou přístupná v rámci celé aplikace.

### Vlastnosti
- **Formát dat**: XML
- **Použití**: Malé množství dat (nastavení, preference uživatele)
- **Viditelnost**: Pouze v rámci aplikace

### Použití
```kotlin
// Získání instance SharedPreferences
val sharedPref = getSharedPreferences("myPref", Context.MODE_PRIVATE)

// Ukládání dat
val editor = sharedPref.edit()
editor.putString("username", "JohnDoe")
editor.putInt("age", 30)
editor.apply()

// Čtení dat
val username = sharedPref.getString("username", "defaultName")
val age = sharedPref.getInt("age", 0)
```

### Klíčové body
1. Data jsou perzistentní mezi spuštěními aplikace.
2. Používejte `apply()` pro asynchronní zápis nebo `commit()` pro synchronní.

---

## 2. Internal Storage

### Popis
Internal Storage umožňuje ukládat data přímo do interního úložiště zařízení. Tato data jsou přístupná pouze aplikaci a jsou automaticky odstraněna při odinstalaci aplikace.

### Použití
```kotlin
// Zápis do souboru
val fileName = "example.txt"
val fileContents = "Hello, World!"
openFileOutput(fileName, Context.MODE_PRIVATE).use {
    it.write(fileContents.toByteArray())
}

// Čtení ze souboru
val fileInput = openFileInput(fileName).bufferedReader().useLines { lines ->
    lines.fold("") { some, text -> "$some\n$text" }
}
```

### Klíčové body
- Data jsou bezpečně uložena a přístupná pouze aplikaci.
- Hodí se pro ukládání citlivých dat.

---

## 3. External Storage

### Popis
External Storage umožňuje ukládat data na externí úložiště zařízení, jako je SD karta nebo interní sdílené úložiště. Tato data mohou být přístupná i jinými aplikacemi.

### Použití
```kotlin
val fileName = "example.txt"
val fileContents = "Hello, External World!"
val file = File(getExternalFilesDir(null), fileName)

// Zápis do souboru
file.writeText(fileContents)

// Čtení ze souboru
val content = file.readText()
```

### Klíčové body
- Vyžaduje oprávnění (`WRITE_EXTERNAL_STORAGE` nebo `READ_EXTERNAL_STORAGE`).
- Není vhodné pro citlivá data.

---

## 4. SQLite

### Popis
SQLite je lehká relační databáze integrovaná do Androidu. Je vhodná pro ukládání strukturovaných dat.

### Použití
```kotlin
val dbHelper = object : SQLiteOpenHelper(context, "myDB", null, 1) {
    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL("CREATE TABLE Users (id INTEGER PRIMARY KEY, name TEXT, age INTEGER)")
    }

    override fun onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {
        db.execSQL("DROP TABLE IF EXISTS Users")
        onCreate(db)
    }
}

val db = dbHelper.writableDatabase
// Vložení dat
val values = ContentValues().apply {
    put("name", "John Doe")
    put("age", 30)
}
db.insert("Users", null, values)
```

### Klíčové body
- Vyžaduje ruční správu schématu.
- Vhodné pro komplexní dotazy a velké množství dat.

---

## 5. Room Database

### Popis
Room je abstrakční vrstva nad SQLite, která usnadňuje práci s databázemi. Nabízí typově bezpečné dotazy a integraci s architekturou Jetpack.

### Použití
```kotlin
@Entity
data class User(
    @PrimaryKey val id: Int,
    val name: String,
    val age: Int
)

@Dao
interface UserDao {
    @Query("SELECT * FROM User")
    fun getAll(): List<User>

    @Insert
    fun insert(user: User)
}

@Database(entities = [User::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
}

// Použití
val db = Room.databaseBuilder(context, AppDatabase::class.java, "myDB").build()
val userDao = db.userDao()
userDao.insert(User(1, "Jane Doe", 25))
```

### Klíčové body
- Vhodné pro moderní aplikace.
- Automatická správa schématu.

---

## 6. Content Providers

### Popis
Content Providers umožňují sdílení dat mezi aplikacemi. Používají URI k identifikaci dat.

### Klíčové body
- Hodí se pro sdílení dat mezi aplikacemi.
- Implementace vyžaduje vytvoření vlastní třídy `ContentProvider`.

---

## 7. DataStore

### Popis
DataStore je moderní alternativa k SharedPreferences, založená na Kotlin coroutines a Flow. Nabízí bezpečné a asynchronní ukládání dat.

### Použití
```kotlin
val Context.dataStore: DataStore<Preferences> by preferencesDataStore(name = "settings")

// Zápis dat
val EXAMPLE_KEY = stringPreferencesKey("example_key")
runBlocking {
    context.dataStore.edit { settings ->
        settings[EXAMPLE_KEY] = "Example Value"
    }
}

// Čtení dat
val exampleFlow: Flow<String> = context.dataStore.data
    .map { preferences -> preferences[EXAMPLE_KEY] ?: "Default Value" }
```

### Klíčové body
- Bezpečnější alternativa k SharedPreferences.
- Vhodné pro aplikace, které využívají Kotlin coroutines.

---

## 8. Cloud-based Storage

### Popis
Cloudové úložiště, jako Firebase nebo AWS, umožňuje ukládat data na vzdálený server. Je vhodné pro aplikace, které potřebují synchronizaci mezi zařízeními.

### Použití (Firebase Realtime Database)
```kotlin
val database = Firebase.database
val myRef = database.getReference("message")

// Zápis dat
myRef.setValue("Hello, Cloud!")

// Čtení dat
myRef.addValueEventListener(object : ValueEventListener {
    override fun onDataChange(snapshot: DataSnapshot) {
        val value = snapshot.getValue(String::class.java)
    }

    override fun onCancelled(error: DatabaseError) {
        // Handle error
    }
})
```

### Klíčové body
- Vyžaduje internetové připojení.
- Hodí se pro aplikace s více uživateli.

---

## Závěr
Každý způsob ukládání dat má své výhody a omezení. Výběr správné metody závisí na povaze aplikace, požadavcích na data a jejich bezpečnost.
