pipeline {
    agent any
    tools {
        // Uzyj dokladnie takiej nazwy, jaka wpisalas w Manage Jenkins -> Tools -> JDK
        jdk 'Java'
    }

    environment {
        JAVA_HOME = tool 'Java'
    }
    stages {
        stage('Checkout') {
            steps {
                // Podmien URL na adres Twojego repozytorium z Zadania 4 (sprawdz tez czy galaz to main czy master)
                git url: 'https://github.com/Zosiasg/app-java.git', branch: 'master'
            }
        }

        stage('Compile') {
            steps {
                // Tworzenie katalogu dla skompilowanych klas
                bat 'if not exist build\\classes mkdir build\\classes'
                // Kompilacja Main.java
                bat '"%JAVA_HOME%\\bin\\javac" -d build\\classes Main.java'
            }
        }

        stage('Prepare Manifest') {
            steps {
                // Umieszcza plik manifestu bezposrednio w katalogu build\classes
                bat 'echo Main-Class: Main > build\\classes\\MANIFEST.MF'
            }
        }

        stage('Package') {
            steps {
                // Pakowanie skompilowanych klas do pliku JAR z plikiem manifestu
                bat 'if not exist build\\jar mkdir build\\jar'
                // Uzywa bezposredniej sciezki do pliku manifestu znajdujacego sie w build\classes
                bat 'cd build\\classes && "%JAVA_HOME%\\bin\\jar" cvmf MANIFEST.MF ..\\jar\\MyApplication.jar *'
            }
        }

        stage('Run') {
            steps {
                // Uruchamianie aplikacji z pliku JAR
                bat '"%JAVA_HOME%\\bin\\java" -jar build\\jar\\MyApplication.jar'
            }
        }
    }
}
