Create a new Java Project in IntelliJ and use Maven Archetype. You can also change your GroupId to set your package structure. 

![Java Project with Maven Archetype](https://github.com/loriemoffitt/lessons/blob/main/new_project.jpg)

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

Create a Connection class below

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

Edit the Run configuration to add the mogodb.uri property to the VM 

![Edit Run Configuration](https://github.com/loriemoffitt/lessons/blob/main/edit_run_config.jpg)