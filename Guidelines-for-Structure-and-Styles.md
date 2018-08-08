Follow these guidelines to write concise, well-organized guides.

# Language

### Be concise.
Edit your first draft to remove redundant information.

Why?

* A long guide is off-putting to even the most eager reader.
* You're wasting the user's time if they're reading words that don't add to their understanding. They're here to learn, not to read your prose.

### Explain concepts clearly.

Explain unfamiliar concepts. Ask yourself what users wouldn't already know or what might confuse them. 

### Use present tense.

Use the present tense most of the time. Stick with the present tense even if you describe the functioning of code when it's compiled, but it's not strictly compiled yet.

Other tenses, such as the future tense and the past perfect tense, add extra words, such as "will" or "had," into your sentences. Tenses other than the present can make your sentences longer and difficult to read.

### Use active voice.

Write primarily in active voice. Make the subjects of your sentences perform the actions instead of being acted upon. Passive sentences are often longer and harder to read and understand. They might also hide the actual actor of the sentence. 

Example:

* Active voice: Implement the @GET annotated methods:
* Passive voice: The @GET annotated methods are implemented in the following code:

### Use second person pronouns; limit first person pronouns.

Avoid using first person pronouns like 'we' and 'I' in guides. First person pronouns are generally unnecessary, and their identity is unclear.

Use "you" to refer to the reader, but this pronoun can also be unnecessary. For example, when giving instructions, state them in the imperative, such as, "Upload the file." The pronoun "you" is implied.


### Use common contractions.

Use common contractions, such as "it's," to make your writing more conversational, but don't use clumsy contractions, such as  "wouldn't". Try not to use "Let's", because you want to limit the first person pronoun "us".


# Listing blocks 

Put code snippets, output, and similar content in single listing blocks. 
(A new layout is the new works which will make everything look pretty :) Don't worry about extremely long code snippets, it won't be a problem once this new layout is implemented. )

Example:

Create the inventory manager class in the `src/main/java/io/openliberty/guides/inventory/InventoryManager.java` file:
```
[source, Java]
----
include::finish/src/main/java/io/openliberty/guides/inventory/InventoryManager.java[tags=**;!copyright;]
----
```

Don't list utility classes, files, and content that helps with the main implementation and does not need to be covered in detail. Instead, mention that the content exists, briefly state what it is used for, and tell the users where they can find it. Add comments into these files so users can learn more if they are interested.

Example:
```
Finally, we are giving you two utility components: a `InventoryUtil` 
class and the `JsonMessages` enum. Both of these can be found under 
`src/main/java/io/openliberty/guides/microprofile/util`.

- The `InventoryUtil` class is responsible for communicating with 
the `system` service to retrieve JVM system properties for a particular 
host that exposes them. Read the Javadoc provided in this class for
more information about its methods.
- The `JsonMessages` enum is used to build JSON Java objects for various 
error cases. Currently its only used to build an error JSON whenever a 
particular host does not exist or is not running the `system` service.
```

### Styling the listing blocks

- Add `role="no_copy"` to listing blocks that users don't need to copy. 

Example:
```
[source, role="no_copy"]
----
this is not important
----
```
- Don't add a dollar sign ($) to the start of all commands in listing blocks， **unless** the command output is also included in the same listing block. 

Example:
```
$ docker ps
CONTAINER ID        IMAGE               CREATED             STATUS              NAMES
2720cea71700        ol-runtime          2 seconds ago       Up 1 second         rest-app
```

### Explaining the code

You can refer to pieces of code from your listing block with method names, class names, annotations, and more. If you cannot refer to a piece of code by a name, list that part of the code again. However, try not to repeat pieces of code that are more than three lines long.

If you extend a file from an earlier guide, follow this approach and take a look at the example.
-  Don't include the file in the start directory.
-  Provide the whole file in the guide instructions.
-  Instruct the reader to create the file in the start directory.
-  Describe only the pieces of the file that are relevant to the current guide.
-  Reference the guide where the rest of the code is described.


# Project structure

Include the following files and directories in your guide repository:

- The `start` directory contains the starting point of the guide with all the base code that the user needs. This directory can include the base application and any utility components.
- The `finish` directory contains the finished application and the code for the application that the user will build. Ensure that a user can go into this directory and execute a build without any failures.
- The `README.adoc` file (your guide in AsciiDoc).
- The `LICENSE` file contains the license agreement for the guide.

Include these additional files and directory if they are necessary.

- Add the `.gitignore` in the root of the repository.
- Add the `.gitkeep` in each directory that is meant to be empty.
- Add the `resources` directory in the root of the repository to store any images or other resources that are needed to compile the AsciiDoc.

Organize your `finish` directory structure like the example: 
```
finish
├── pom.xml
└── src
    ├── main
    │   ├── java
    │   │   └── io
    │   │       └── openliberty
    │   │           └── guides
    │   │               ├── common
    │   │               │   └── JsonMessages.java
    │   │               ├── inventory
    │   │               │   ├── InventoryApplication.java
    │   │               │   ├── InventoryManager.java
    │   │               │   ├── InventoryResource.java
    │   │               │   └── util
    │   │               │       └── InventoryUtil.java
    │   │               └── system
    │   │                   ├── PropertiesResource.java
    │   │                   └── SystemApplication.java
    │   ├── liberty
    │   │   └── config
    │   │       └── server.xml
    │   └── webapp
    │       ├── META-INF
    │       │   └── MANIFEST.MF
    │       ├── WEB-INF
    │       │   └── web.xml
    │       └── index.html
    └── test
        └── java
            └── it
                └── io
                    └── openliberty
                        └── guides
                            └── inventory
                                └── EndpointTest.java
```

- Create the main build file, such as a `pom.xml` file or a `gradle.build` file, in the root of the `finish` directory.
- Place each module in its own directory in the `src/io/openliberty/guides/` directory so that it resembles `src/io/openliberty/guides/{module_name}`. 
e.g. `src/io/openliberty/guides/inventory`
- Use the `src/io/openliberty/guides/common` common directory to keep any common files for all modules.
- Each module can either overwrite the common files in the common directory or include its own utility files. Store these files in the util directory in the `src/io/openliberty/guides/{module_name}/util` module directory or in another similar directory. 
e.g. `src/io/openliberty/guides/inventory/util`

Organize your `start` directory structure like the example: 
```
start
├── pom.xml
└── src
    ├── main
    │   ├── java
    │   │   └── io
    │   │       └── openliberty
    │   │           └── guides
    │   │               ├── common
    │   │               │   └── JsonMessages.java
    │   │               ├── inventory
    │   │               │   └── util
    │   │               │       └── InventoryUtil.java
    │   │               └── system
    │   │                   ├── PropertiesResource.java
    │   │                   └── SystemApplication.java
    │   ├── liberty
    │   │   └── config
    │   │       └── server.xml
    │   └── webapp
    │       ├── META-INF
    │       │   └── MANIFEST.MF
    │       ├── WEB-INF
    │       │   └── web.xml
    │       └── index.html
    └── test
        └── java
            └── it
                └── io
                    └── openliberty
                        └── guides
                            └── inventory
                                └── .gitkeep
```

- Create all the directories for the user, but do **NOT** create the files that you want the user to add. 
- To enable Git to track empty directories, place an empty `.gitkeep` file into those directories.


# Writing tests
- When you use the `assertEquals()` method, always define the expected and actual results as separate variable. 

Example:
```
int expected = 3;
int actual = <your code>;
assertEquals("Message here", expected, actual);
```

# Formatting
- Format section headers without code phrases. Don't use backquote marks (\`\`) in section headers. For example, instead of writing "Creating a `filename` class", write "Creating a filename class".
- Wrap lines at 88 characters to maintain readability in editors and on the website.
- Use 4 spaces instead of tabs for indentation.