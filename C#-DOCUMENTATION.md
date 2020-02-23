 	 	 	 	           C# DOCUMENTATION 
XML DOCUMENTATION TAGS- 
XML documentation tags are a special kind of comment in C#. One can add them above a class definition, or above methods, operators, indexers, constructors, and properties. The tags allow adding valuable information about the member that’s been described. The exact tags one uses depends on both the type of member one’s documenting and on some characteristics of said member.
  
DOCUMENTATION TOOLS –
 
1. INTELLISENSE- 
 
The content one expresses using XML documentation tags is used in several ways to display useful information about one’s artifacts. One of the most useful of such mechanisms is the Intellisense feature in Visual Studio. Intellisense turns one’s XML comments into help messages that show up when one is using VS. 

2. DOCUMENTATION GENERATION-  
One of the solutions to get documentation from documentation tags is the “explorer window”. When right-clicked on the relevant project, a new window shows up called “Build Tap” and on the bottom of the window. 
Then if the XML documentation is checked and a path for an XML file is entered then every time an application is built, an XML output file will be generated, containing the documentation comments for the project. 

3. PANDOC- 
This tool can convert to and from many document formats like if documentation is written in markdown, versioned along with the source code. During the build, one could use PANDOC to convert the markdown files to HTML and upload them to the server. 

4. STYLECOP- 
This tool is an automatic enforcer for the code standards and it’s one of the rules is that it validates the presence of XML documentation comments for every public member of the application and when someone writes a code using homogenous style across the board, it helps one to “self-documenting code” front as well. 

5. GHOSTDOC- 
This tool generates the XML documentation tags for one based on the existing code for one’s methods, indexes, classes, and other artifacts. It also checks the spelling of one’s C# code which matters. There’s a chance to review the generated documentation and change as needed. 
 
