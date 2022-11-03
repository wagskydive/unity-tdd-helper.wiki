Welcome to the unity-tdd-helper wiki!

## public class ClassBuilder


### Members
##### public string Workfolder
* Contains the path to the workfolder
#####  Keywords keywords
* references a Keywords object that is meant for replacement in template files


##### public ClassBuilder(string configPath, string keywordsPath)
* checks weather the file strings are valid

##### public Architecture ReadArchitecture(string architecturePath)
* Reads the architecture from the given path
* returns the architecture object

##### public void CreateFile(string fileName)
* Creates a file with the given name

##### public void WriteIntoFile(string filePath, string content)
* Writes the given content into the file at the given path

##### public void ReadKeywords(string keywordsPath)
* Reads the keywords from the given path

##### public void ReadTemplate(string templatePath)
* Reads the template from the given path

##### Functionality

* Creates File 
* Writes Into File
* Reads template_test_class_keyword from Architecture Config YML
* Reads template_class_cstemplate File
* Replaces Keywords As Defined
* Creates Architecture Instance from json files
* Creates Output in architecture json files



## Public Class ClassRepresentation
* Contains relevant data for the class representation