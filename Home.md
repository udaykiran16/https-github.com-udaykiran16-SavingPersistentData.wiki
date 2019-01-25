Title: Saving persistent Data in Unity

Overview:
1. serialization concept
2. playerprefs
3. SimpleJSON library(Third-party)
4. Creating Persistent Data System.

Prerequisites:
Basics of C# scripting in Unity3D

1. Serialization Concept:
Serialization is the automatic process of transforming data structures or object states 
into a format that Unity can store and reconstruct later.

A. Variables: Use the [Serialzable] attribute before the variable to be serialized.
Example:

    [SerializeField]
    private int shots;

B. Classes: Use [System.Serializable] attribute before the class to be serialized.
Example:

[System.Serializable]
public class Matrix {
    [System.Serializable]
    public class mRow {
        public List<float> aRow = new List<float>();
    }

2. PlayerPrefs:
Stores and accesses player preferences between game sessions.

On Windows, PlayerPrefs are stored in the registry under HKCU\Software\[company name]\[product name] key, 
where company and product names are the names set up in Project Settings.

On Android data is stored (persisted) on the device. The data is saved in SharedPreferences. 
C#/JavaScript, Android Java and Native code can all access the PlayerPrefs data. The PlayerPrefs data is 
physically stored in /data/data/pkg-name/shared_prefs/pkg-name.xml.


DeleteAll	Removes all keys and values from the preferences. Use with caution.
DeleteKey	Removes key and its corresponding value from the preferences.
GetFloat	Returns the value corresponding to key in the preference file if it exists.
GetInt	        Returns the value corresponding to key in the preference file if it exists.
GetString	Returns the value corresponding to key in the preference file if it exists.
HasKey	        Returns true if key exists in the preferences.
Save	        Writes all modified preferences to disk.
SetFloat	Sets the value of the preference identified by key.
SetInt	        Sets the value of the preference identified by key.
SetString	Sets the value of the preference identified by key.

Example:

        //Setting the integer value of "score" in playerprefs.
        PlayerPrefs.SetInt("Score", 20);

3. SimpleJSON library(Third-party)
Ref: http://wiki.unity3d.com/index.php/SimpleJSON

SimpleJSON is an easy to use JSON parser and builder. To use SimpleJSON in Unity you just have to
 copy the SimpleJSON.cs file into your projects "plugins" folder inside your assets folder.
To use SimpleJSON in C# you have to add this line at the top of your script:

using SimpleJSON;

Creation of JSON node: 
Create the JSON node by using the JSON node object from the class "JSON node" defined in SimpleJson
Example:

        // create a new JSON
        JSONNode initializePlayerStatsDataJSON = JSON.Parse("{}");

By creating the object, an empty node is created with no key values. We can access the data in the node in the corresponding registry.

Initialization is done by using object of json node along with the datatype requirement. "[ ]" are used to approach the path of variable 
and the datatype is analyzed by using (AsInt,AsBool,AsFloat,AsDouble) which are declared in JSONdata class in SimpleJson.If you are using 
any string value then you can use Add(string aKey,JSONNode aItem),Remove(string aKey),Remove(int aIndex).

After initializing, we need to save the data in the playerprefs by using SetString().Data in JSONnode is saved by using Tojson(int a) as 
Tojson returns the initialized value and lastly save() is used to save the data.

Saving Data in JSON node:

Example:

         initializePlayerStatsDataJSON["PlayerStats"]["shots"].AsInt = 0;

        //Now lets save it
        PlayerPrefs.SetString(GameSettings.PLAYER_STATS_PP, initializePlayerStatsDataJSON.ToJSON(1));
        PlayerPrefs.Save();

Retrieving Data from JSON node:

Example:
        //Now lets get our player prefs saves. We know that it has been initialized so we can get it from the player prefs.
        JSONNode PlayerStats = JSON.Parse(PlayerPrefs.GetString(GameSettings.PLAYER_STATS_PP));

        // Get the shots saved

        shots = PlayerStats["PlayerStats"]["shots"].AsInt;

4. Creating Persistent Data System:

We organize the game data by creating a script

Example:

//`public class GameSettings : MonoBehaviour
{
    #region PLAYER PREFS
    public static string LEVEL_DATA_PP = "LEVEL_DATA_PP";
    public static string SOUND_STATE_PP = "SOUND_STATE_PP";
    public static string PLAYER_STATS_PP = "PLAYER_STATS_PP";
    #endregion
}`
