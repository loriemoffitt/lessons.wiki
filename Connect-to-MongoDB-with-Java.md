# Create Maven Java Project in IntelliJ
Create a new Java Project in IntelliJ and use Maven Archetype. You can also change your GroupId to set your package structure. 

![new_project](https://github.com/loriemoffitt/lessons/blob/main/new_project.jpg)


Locate the pom.xml file and add the MongoDB dependency to your list of dependencies. Add the following dependency to your dependencies section. 

```
<dependency>
        <groupId>org.mongodb</groupId>
        <artifactId>mongodb-driver-sync</artifactId>
        <version>4.7.1</version>
</dependency>
```

![pom.xml](https://github.com/loriemoffitt/lessons/blob/main/pom.jpg)

After editing your pom.xml you need to reload your maven project.  If the Maven window is not visible, click the Maven tab on the far right of the screen (highlighted below).  

![Maven tab](https://github.com/loriemoffitt/lessons/blob/main/maven_tab.jpg)

Next refresh the Maven project by clicking the refresh button (highlighted below). 

![Reload Maven](https://github.com/loriemoffitt/lessons/blob/main/reload_maven.jpg)

# Create the Connection class
Create a new java class named Connection like the class below

```
package com.mongodb.quickstart;

import com.mongodb.client.MongoClient;
import com.mongodb.client.MongoClients;
import org.bson.Document;

import java.util.ArrayList;
import java.util.List;

public class Connection {

    public static void main(String[] args) {
        String connectionString = System.getProperty("mongodb.uri");
        try (MongoClient mongoClient = MongoClients.create(connectionString)) {
            List<Document> databases = mongoClient.listDatabases().into(new ArrayList<>());
            databases.forEach(db -> System.out.println(db.toJson()));
        }
    }
}
```
![Connection Class](https://github.com/loriemoffitt/lessons/blob/main/connection_class.jpg)

# Obtain Connection string from MongoDB Atlas
Login to MongoDB Atlas to obtain your connection string.
Log into your Atlas Cluster and click "Database" on the left, then click the Connect button in the middle of the screen (shown below). 

![Connect Button](https://github.com/loriemoffitt/lessons/blob/main/connect_button.jpg)

Next, click the "Drivers" button and then copy the connection screen near the bottom. 

![Connection String](https://github.com/loriemoffitt/lessons/blob/main/connection_string.jpg)




# Switch back to IntelliJ

Edit the Run configuration to add the mogodb.uri property to the VM options.  From the top menu select Run->Edit Configurations.  Add a new Application configuration.  Select your main class to be the Connection class we created.  Add a section for VM Options. Enter the following into the VM options field: 

```
-Dmongodb.uri="mongodb+srv://<user>:<password>@cluster0.xvwd3di.mongodb.net/?retryWrites=true&w=majority&appName=Cluster0"
```

Be sure to change the **<user>:<password>** section to contain the user and password to your MongoDB database. 

![Edit Run Configuration](https://github.com/loriemoffitt/lessons/blob/main/edit_run_config.jpg)

Run your application.  You should see the list of databases upon success. 

![Successful Run](https://github.com/loriemoffitt/lessons/blob/main/success.jpg)



