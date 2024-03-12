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

