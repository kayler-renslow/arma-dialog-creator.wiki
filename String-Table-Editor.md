![string table editor](http://i.imgur.com/rzDCRR9.png)
The String Table editor allows you to edit [Stringtable.xml](https://community.bistudio.com/wiki/Stringtable.xml) files.

### Menu Bar
![menu bar](http://i.imgur.com/GquGPRL.png)

* ![reload](http://i.imgur.com/NmqBcZA.png) : Reload the String Table from file
* ![save](http://i.imgur.com/osHqDPZ.png) : Save the String Table to file
* ![remove key](http://i.imgur.com/NMXCB2K.png) : Removes the selected key
* ![insert key](http://i.imgur.com/O5b36jJ.png) : Inserts a new key


## Search
Below are different methods for searching for String Table keys. Every searching method is case insensitive.

### Search by Key ID
By default, the search field will search by key IDs. The results will include all keys that contain the search text.

**Example 1** - find all keys that have `altis` in the key's name: `altis`

### Search by text
You can search by text content of a String Table key by typing `"` or `'` at the beginning of the search query. The results will contain every case where the key's value contains the text (you don't have to search for whole words).

**Note:** keys will be matched based upon text content in all languages. For example, you can search for German words despite the editor showing all the key's values in English.

**Example 1** - find all keys with text "Altis": `"altis`  
**Example 2** - find all keys with text "tan" because someone wrote Tanao instead of Tanoa: `"tan`

### Search by Language Support
To find all keys that have a value for a language, type `+` at the beginning of the search query. To find all keys that don't have a value for a language, type `!` instead. You do not need to spell out the entire language to get matches.

**Example 1** - find all keys that don't have language "Spanish": `!spanish`  
**Example 2** - find all keys that do have language "Spanish": `+spanish`
**Example 3** - find all keys that do have language with the letter "e" in the name: `+e`

### Search by Package and Container
Searching by Package and Container starts with `/` in the search query. It takes the format: `PACKAGE/CONTAINER` where PACKAGE is the package name and CONTAINER is the container name. You can also search deeper than one container. To do this, just add another `/`: `PACKAGE/CONTAINER1/CONTAINER2/CONTAINER3`.

To ignore package names and to search just by containers, type `//CONTAINER`.

Both package names and container names can also be `.`, which means no package/container defined. This is different than ignoring names.

**Example 1** - find keys with package name `package`: `/package`  
**Example 2** - find keys with container name `container` and ignore all package names: `//container`  
**Example 3** - find keys with package name `package` and container name `container`: `/package/container`  
**Example 4** - find keys that aren't in a package: `/.`  
**Example 5** - find keys that don't have a container with all package names ignored: `//.`  
**Example 6** - find keys with no package and any container: `/./`  
**Example 7** - find keys that are nested in 3 containers, ignoring the package name, first container and second container, and the last container name contains `container3`: `////container3`  

## Editing

### Editing Key's Language Values
![language value editor](http://i.imgur.com/Z6DS9ao.png)

Here you can edit the values for each of the languages. Each language is clickable.

### Editing Key Stuff
![key attributes](http://i.imgur.com/z2OmbVA.png)

#### Add Language
To add a Language to a key, use this option. 

#### Remove Language
To remove a Language to a key, use this option. 

#### Edit Package
To edit the key's package name, use this option. Typing nothing in the text field will clear the package.

#### Edit Container(s)
![edit container popup](http://i.imgur.com/yKbcZx5.png)

To edit the containers, use this option. The containers will be written to XML in this fashion ([container] represents a GUI element):
`[container1] [container2]` ->
```xml
<Container name="container1">
    <Container name="container2"></Container>
</Container>
```

Icon Helper
* ![remove container icon](http://i.imgur.com/NMXCB2K.png) : Removes the right most container
* ![append container icon](http://i.imgur.com/O5b36jJ.png) : Appends an empty container


#### Rename ID
Here, you can rename the String Table's ID. This is safe for changing within the Project, but be careful because it won't change anything outside the current Project!

## Configuration
![configuration tab](http://i.imgur.com/9M0BF8G.png)

Here, you can specify how the String Table editor presents its data. By changing "Preview Language", all keys in the Edit tab will present their text content in that specified Preview Language. If a key doesn't have the specified Preview Language, it will just present a language that it does have.

## Graphs
![graphs tab](http://i.imgur.com/aCcsHEa.png)

Here you can check how well languages are supported across all of your String Table keys.