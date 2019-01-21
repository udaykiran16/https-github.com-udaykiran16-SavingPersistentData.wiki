Welcome to the https-github.com-udaykiran16-SavingPersistentData wiki!
**# Saving Data In JSON:**
# JSON UTILITY : 
* As we know playerprefs is the platform where we save the data in the unity. So, when we try to save the running data in the unity the data is stored in the corresponding registry. To check the data in the registry "open the registry manager from run command".Select the HKEY_CURRENT_USER/SOFTWARE/COMPANY NAME/PROJECT_NAME. 
* So, Now we need to save the data in JSON format but not as an extension, this can be done by saving the data in JSON node.
* To create the JSON node we need to import the "SimpleJson" library.
* Creating JsonNode: Create the JSON node by using the JSON node object from the class "JSON node" defined in SimpleJson.
* By creating the object, an empty node is created with no key values. We can access the data in the node in the corresponding registry.
* Firstly, make sure that the variables you want to save in the JSON are declared.
 Saving the data in the JSON:
* First, check whether the keys in the playerprefs are empty or not by the help of any conditional loop/statements using "PlayerPrefs.Haskey()", it returns the bool value.
*If there are no keys available then go for initializing the data which you want to store.
    
#  Initialization:  #         
* Initializing the data is done by declaring the object of the json node to parse an empty file using " JSON.parse("{}") .
* Next, we need to initialize the data with our required values.
* Initialization is done by using object of json node along with the datatype requirement. "[ ]" are used to approach the path of variable and the datatype is analyzed by using (AsInt,AsBool,AsFloat,AsDouble) which are declared in JSONdata class in SimpleJson.If you are using any string value then you can use  Add(string aKey,JSONNode aItem),Remove(string aKey),Remove(int aIndex).
* After initializing, we need to save the data in the playerprefs by using SetString().Data in JSONnode is saved by using Tojson(int a) as Tojson returns the initialized value and lastly save() is used to save the data.  
* This is done if there is no key in the JSONnode while running.*
* ## BACKING UP VALUES:
* So, if there is any key in the JSONnode then we need to get the key values i.e, we need to retrieve the data from the JSONnode creating object and using GetString().
* Save the retrieved into the variables.
* Displaying the values is optional.

# UPDATION : 
* So as the data is initialized with required conditions.The data also has the updates since the data in the game will be changing accurately.
* The data updation is done by getting the data from the playerprefs using GetString() i.e, retrieving the stored data from the playerprefs using JSONnode.
* The retrieved data is assigned to the variables.
* Next, the data updation is done by assigning the values to the variables.
* After updating, we need to save the data in the playerprefs by using SetString().Data in JSONnode is saved by using Tojson(int a) as Tojson returns the initialized value and lastly save() is used to save the data.     
    
# SimpleJson : 
* SimpleJSON is an easy to use JSON parser and builder. It uses strong typed classes for the different JSONTypes. 
* The parser / builder does now distinguish between different value types. Number, boolean and null will now be handled correctly.
* To use SimpleJSON in Unity you just have to copy the SimpleJSON.cs file into your projects "plugins" folder inside your assets folder.

 