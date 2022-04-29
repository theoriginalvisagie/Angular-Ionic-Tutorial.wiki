# Getting Started:

# What is Ionic?

Ionic is used to have one codebase (CSS, JavaScript and HTML) to generate Web Apps, Progressive Web Apps, IOS and Android Apps.

* Progressive Web Apps:
  * Looks and feels like a native mobile app.
  * Doesn't get distributed thorough Play Store/App Store.
  * Search through search engine i.e. Google.
  * Fast and provides offline functionality.

## Ionic Platform:

At it's core Ionic is a set of web components. 
Ionic works with Capacitor(a tool) that takes your Ionic Web App and raps it in a web view that get's transformed into a native mobile app container. Capacitor is more or less a modern version of Cordova.

Ionic CLI works with other CLI's like the Angular CLI. The CLI allows for:
* Creation of web app.
* Live-reload
* Bundling
* Optimization

# Understanding The Ionic Ecosystem

Ionic has 3 main "Components", Web Components, Tools and CLI.
  * Web Components are the "HTML" elements you see on the screen/UI.
  `<ion-card> <ion-avatar> <ion-icon>`

  * The Tools are used to "convert" a Web app into a Native Mobile App.
  * CLI is used to speed up the development of your app

All of these allow you to build one codebase and use it across multiple platforms.

![Diagram1](https://user-images.githubusercontent.com/67701001/164709763-fc37ce94-e1fd-4d06-bcff-899c67ad1a01.jpg)

## An Ionic Project

Code can be written in vanilla JavaScript or a front-end framework i.e. Angular

1. Your Code.
2. Front-end Framework(optional).
3. Ionic Framework (Components are built with Stencil).
4. Capacitor (Acts as a bridge between Web App and Native App).

# What is Angular?

Angular is a framework that makes development of JavaScript Web Apps easier in a single page application. Pages are re-rendered through JavaScript an gives the illusion of pages being reloaded or navigation.

Angular helps with two main points:
* State/Data management
* Routing/Navigation


***

### Side Note:
Ionic works with vanilla JavaScript or other front end frameworks i.e. React/Vue.

***

# First Ionic App.

Install recourses from main page [Resources Needed](https://github.com/theoriginalvisagie/Angular-Ionic-Tutorial/wiki#resources-needed) section.

***
Launch your command line tool as admin.
***

1. Run the following command in a command line tool, i.e. CMD/PowerShell.
```
npm install -g ionic
```
  * the "-g" installs Ionic CLI globally on your machine.

2. Within your command line navigate to the folder that you wish to store your project in and then write the following line of code.
```
ionic start
```
  * When asked if you want to use the app creation wizard, select no.
  * Select Angular as framework
  * Follow the steps and give your project a name.
  * For now select the blank template.
  * If you want when prompted, you can create an ionic account, but it's not required.

3. When asked to use Ionic app flow, simply select no.
4. Navigate into your project folder within the command line and type in:
```
ionic serve
```
 * Ionic Serve runs the app in your browser.
 * To quite the app head over to your command line and hit "ctrl+c".

### Inside the project folder.

Navigate to app/home.
In Here are all the files you will be using to build your app. Files that end with a .html extension are your html files that will be surfaced to the user (the look of your app). They contain the Ionic Web Components we learned about earlier.
EX.

```
<ion-header>
  <ion-toolbar>
    <ion-title>
      Ionic Blank
    </ion-title>
  </ion-toolbar>
</ion-header>
```

A little bit more on [Ionic Web Components](https://ionicframework.com/docs/components)

## Building Native Apps With Ionic:

You could compile your code to native code using Capacitor/Cordova ex, Java for Android or Object C / Swift for IOS.
Your app can be wrapped in a web view that displays within a native "container" on your device. 

Ionic uses a mobile app "shell" that contains your web app within it. Cordova/Capacitor gives you a bridge to be able to use native functionality within your web app i.e. GPS or camera.

![Screenshot 2022-04-29 112750](https://user-images.githubusercontent.com/67701001/165919142-f5cd9ccc-dd86-4344-a459-5f1deb5995b4.jpg)




