Welcome to the gui_java wiki!

"vmArgs": "--module-path \"Your Path To The lib Folder" --add-modules javafx.controls,javafx.fxml"

"vmArgs": "--module-path ${workspaceFolder}/lib/javafx-sdk-17.0.1/lib --add-modules javafx.controls,javafx.fxml"

Run javafx with docker

https://aboullaite.me/javafx-docker/

Original:
{
    "configurations": [
        {
           "type": "java",
           "name": "Launch App",
           "request": "launch",
           "cwd": "${workspaceFolder}",
           "console": "internalConsole",
           "stopOnEntry": false,
           "mainClass": "com.mycompany.app.App",
           "args": "",
           "projectName": "my-app"
       }
    
        
    ]
}

work space

/workspaces/gui_java/src/main/javafx/pom.xml

output

/usr/bin/env /usr/lib/jvm/msopenjdk-current/bin/java -XX:+ShowCodeDetailsInExceptionMessages -cp /home/vscode/.vscode-remote/data/User/workspaceStorage/-37ac8270-3/redhat.java/jdt_ws/jdt.ls-java-project/bin com.mycompany.app.App 

https://hub.docker.com/_/microsoft-openjdk-jdk

