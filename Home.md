Deploying to Cloud Foundry from STS

This guide walks you through the process of deploying a "HasshMaapServiceBroker" Spring application to Cloud Foundry from Spring Tool Suite (STS).

You’ll build an application which will accept HTTP GET requests at:

https://hashmaapservicebroker.cfapps.io

The myname portion of the URL is what you will change when you deploy your application to Cloud Foundry through STS, to avoid host-taken errors during deployment

Required tools:
Spring Tool Suite (STS)
JDK 8 or later
Pivotal Web Services (PWS) account
Spring Boot Dashboard

Download and unzip the source repository for this guide, or clone it using Git: git clone https://github.com/spring-guides/gs-serving-web-content.git

Build with Gradle.

Once the code downloaded from repository ,import project to the STS as Gradle project

Create a Gradle build file

Below is the initial Gradle build file.

build.gradle
/******************Start*********************/ 
apply plugin: 'java'
apply plugin: 'spring-boot'
apply plugin: 'cloudfoundry' 
apply plugin: 'jacoco'

buildscript {
    ext {
        springBootVersion = '1.3.5.RELEASE'
    }
    repositories {
        jcenter()
        mavenCentral()
        maven {url "http://plugins.gradle.org/m2/"}
    }
    dependencies {
        classpath("org.springframework.boot:spring-boot-gradle-plugin:${springBootVersion}")
        classpath("org.cloudfoundry:cf-gradle-plugin:1.1.2")
        
    }

  }

//Application jar name and version

jar {
    baseName = 'HashMapServiceBroker'
    version = '0.0.1-SNAPSHOT'
}

//JDK version 
sourceCompatibility = 1.8
targetCompatibility = 1.8



repositories {
    mavenCentral()
    jcenter()
}

configurations {
    providedRuntime
}

//unit and functional scripts
sourceSets {

test {
    java.srcDirs = ['src/test/unit/java']
    }
    functionalTest {
        java {
            srcDir 'src/test/functional/java'
           
        }
        resources {
            srcDir 'src/test/functional/resources'
        }
    }
}


configurations {
    functionalTestCompile.extendsFrom testCompile
    functionalTestRuntime.extendsFrom testRuntime
 }



//Jars required to compile and run the applications 
dependencies {
    compile('org.springframework.boot:spring-boot-starter-web')
  
    
    //cloud connector jar
    compile ('org.springframework.cloud:spring-cloud-spring-service-connector:1.2.2.RELEASE')
    compile ('org.springframework.cloud:spring-cloud-cloudfoundry-connector:1.2.2.RELEASE')
    compile('org.apache.commons:commons-lang3:3.4')
    compile('commons-collections:commons-collections:3.2.2')
    
    
    
   
    
    
    
    providedRuntime('org.springframework.boot:spring-boot-starter-tomcat')
   
    testCompile('org.springframework.boot:spring-boot-starter-test')

    //required to run functional test
    functionalTestCompile sourceSets.main.output
    functionalTestCompile configurations.testCompile
    functionalTestCompile sourceSets.test.output
    functionalTestRuntime configurations.testRuntime
    
}


//Defined Functional task

task functionalTest(type: Test) {
    testClassesDir = sourceSets.functionalTest.output.classesDir
    classpath += sourceSets.functionalTest.runtimeClasspath
}

tasks.withType(Test) {
    reports.html.destination = file("${reporting.baseDir}/${name}")
 }


cloudfoundry {
      application = project.getProperty("application")
      target = project.getProperty("target")
      space = project.getProperty("space")      
      file = file("build/libs/HashMapServiceBroker-0.0.1-SNAPSHOT.jar")
      memory = 512
      instances = 1
      env = [ "key": "value" ]
      services {    
            "cares-db" { 
                        bind= true 
                       }     
              } 
}


//code for generating logs for HashMapServiceBroker
/*
import org.gradle.internal.logging.*
def taskName = project.getGradle().startParameter.taskNames.get(0);
def logDir = "${rootDir}/HashMapServiceBroker_logs"         
if(taskName.equals("build")) {
                logDir = "${rootDir}/HashMapServiceBroker_logs"
} else if(taskName.equals("test")) {
                logDir = "${rootDir}/HashMapServiceBroker_logs"
} else if(taskName.equals("deploy")) {
                logDir = "${rootDir}/HashMapServiceBroker_logs"
} 
mkdir("${logDir}")
def tstamp = new Date().format('yyyy-MM-dd_HH-mm-ss')
def logFile = new File("${logDir}/${tstamp}_${taskName}.log")
System.setProperty('org.gradle.color.error', 'RED')
gradle.services.get(LoggingOutputInternal).addStandardOutputListener (new StandardOutputListener () {
    void onOutput(CharSequence output) {
        logFile << output
    }
})
gradle.services.get(LoggingOutputInternal).addStandardErrorListener (new StandardOutputListener () {
    void onOutput(CharSequence output) {
        logFile << output
    }
})

*/

task unitTest << {
println "Running unit tests"
}
unitTest.dependsOn test

/******************End*********************/ 


@SpringBootApplication is a convenience annotation that adds all of the following:

@Configuration tags the class as a source of bean definitions for the application context.
@EnableAutoConfiguration tells Spring Boot to start adding beans based on classpath settings, other beans, and various property settings.



Installing STS

If you don’t have STS installed yet, visit the link up above. From there, you can download a copy for your platform. To install it simply unpack the downloaded archive.

When you’re done, go ahead and launch STS.

Spring Boot Dashboard

The Spring Boot Dashboard is what you will use to deploy your application to Cloud Foundry, and is included in STS version 3.7.1 or higher. It is required for this guide.

Creating a Cloud Foundry Target

You first need to create a target to a Cloud Foundry organization and space where you would like to deploy your application.

To create a Cloud Foundry target, first open the Boot Dashboard view.

You can click on the Boot Dashboard button in the main STS toolbar:

STS Toolbar
Or you can open it through the Eclipse Show View menu:

Window → Show View → Other → Spring → Boot Dashboard

Once visible, click on the '+' button on the top right of the Boot Dashboard toolbar to open the Cloud Foundry Target wizard.

Boot Dashboard
In the wizard, enter your PWS credentials, and click "Select Space" to select a Cloud Foundry organization and space to connect to. Once a space is selected, click "Finish" to create the target.

Select Space
The target will now appear in the Boot Dashboard.


Import the HashMaapServiceBroker Application

Now you can import HashMaapServiceBroker application that serves web content. You will be deploying this to Cloud Foundry.

In STS, open the "Import Spring Getting Started Content" wizard:
n the search field, enter "sts cloud foundry" and the sts-cloud-foundry-deployment guide should appear

Select the build type.
Select the "default" code set.
Click "Finish".
The import wizard will create a new project in your workspace called "gs-sts-cloud-foundry-deployment".
Deploying to Cloud Foundry

Now simply drag and drop the project to your Cloud Foundry target in the Boot Dashboard.

Drag and Drop
This will open the deployment manifest dialogue. Boot Dashboard uses Cloud Foundry manifest.yml to specify deployment details for your application, including the application name, host, memory, and services to bind.

You can either use an existing manifest.yml file that you have added to your Spring Boot project, or you can select "manual" to use default values generated by the dialogue.

In manual mode, no manifest.yml file is created in your project.

To ensure that the URL for the application has not yet been taken by another application, and avoid host-taken errors during deployment, specify a different host in the manifest.yml editor inside the dialogue.
Deployment Manifest Dialogue
Once you have finished configuring your application, click "OK" to complete the deployment.

The deployment may take some time, but as the application is being deployed and started, the application’s console will automatically open and indicate progress. Both the console and the Boot Dashboard view will show when the application has successfully started and is running. The Boot Dashboard icon for the application will turn into a green "up" arrow.

Console
Test the Application

Now that your application is running on Cloud Foundry, you can open the application’s web site within STS by double-clicking on the application in the Boot Dashboard. This will open a default web browser.

In the browser, append:
Case1: Adding Instanceid to the ServiceHashMap broker
https://hashmaapservicebroker.cfapps.io/customers/INSTANCEID1

Response:HTTP/1.1 201 Created
 
Case2:Adding  Key Value to the added Instanceid
https://hashmaapservicebroker.cfapps.io/customers/INSTANCEID1/KEY1/VALUE1

Response:HTTP/1.1 201 Created

Case 3:Getting  the value for the instanceid and KEY

https://hashmaapservicebroker.cfapps.io/customers/INSTANCEID1/KEY1

Response:HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Content-Type: text/plain;charset=UTF-8
Content-Length: 6
Date: Wed, 21 Dec 2016 13:02:39 GMT
VALUE1

Case4: Deleting the value for the provided instanceid and key
https://hashmaapservicebroker.cfapps.io/customers/INSTANCEID1/KEY1
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Content-Type: text/plain;charset=UTF-8
Content-Length: 6
Date: Wed, 21 Dec 2016 13:05:32 GMT


