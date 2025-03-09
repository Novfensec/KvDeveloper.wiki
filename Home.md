# 🚀 Welcome to KvDeveloper's Wiki  

## **Introduction**

<img src="https://raw.githubusercontent.com/Novfensec/KvDeveloper/main/kvdeveloper/assets/image_library/kvdeveloper/kvdeveloper_logo256.png" height="178" align="right" padding="11"/>

**KvDeveloper** is a **CLI** to manage Kivy and KivyMD applications. Inspired by Expo CLI for React Native, **KvDeveloper** provides starter templates and essential functionalities to kickstart your projects with ease. **KvDeveloper** is a powerful command-line tool designed to **simplify and enhance** the development experience for **Kivy and KivyMD** applications. It provides an intuitive workflow, prebuilt templates, live reloading, and automation for faster app development.  

> Whether you're a **beginner** or an **experienced developer**, this documentation will guide you through everything you need to know about using KvDeveloper efficiently.  

## **📌 Key Features**
- [x] **Scaffold Kivy & KivyMD Apps** with prebuilt templates  
- [x] **Inbuilt Live Hot Reloading** for rapid development  
- [x] **Automated Commands** to create screens, views, and structures  
- [x] **Prebuilt UI Components** for quicker UI development  
- [x] **Easy APK Builds** with automated workflow integration  
- [x] **Starter Templates**: Quickly create new Kivy and KivyMD projects with predefined templates.
- [x] **Layouts**: Build standard screens rapidly with prebuilt designs. Add layouts to any screen with a single command, making the development process faster and more efficient.
- [x] **MVC Structure**: Includes templates with Model-View-Controller (MVC) architecture. `(recommended KivyMD==2.0.1.dev0)`
- [x] **Navigation and Toolbar**: Templates with built-in navigation and toolbar screens.
- [x] **Customizable**: Easily extend and customize the templates and layouts to fit your project needs.
- [x] **Build Workflows and Jupyter Notebooks**: Generates build workflows for github based conversions and jupyter notebooks for colab based converions.

## **📂 Documentation Structure**  
The KvDeveloper documentation is divided into several sections:  

- 📖 **[Getting Started](#getting-started)** – Installation & first steps  
- 🛠 **[Commands](#commands)** – Complete list of CLI commands  
- 📌 **[Templates](#templates)** – Using prebuilt app structures  
- ⚡ **[Hot Reload](#hot-reload)** – Live coding with instant preview  
- 📦 **[Packaging](#packaging)** – Creating APKs & executables  
- 🚀 **[Advanced Features](#advanced-features)** – Custom workflows, automation

## **🛠Installation**
- Install KvDeveloper using pip:

    ```bash
    pip install kvdeveloper
    ```

    **OR**

    ```bash
    pip install kvdeveloper[all]
    ```

- Install development version using pip `(requires git installation)`:

    ```bash
    pip install git+https://github.com/Novfensec/KvDeveloper.git@main
    ```

    **OR**

    ```bash
    pip install https://github.com/Novfensec/KvDeveloper/archive/main.zip
    ```

## **💡 Quick Start**  
Create a new **KivyMD** project with a **navigation toolbar** template:  
```sh
kvdeveloper create-app MyApp --template nav_toolbar
```  

Add a **new screen** to your project:  
```sh
kvdeveloper add-screen LoginScreen
```  

Run your app with **live preview**:  
```sh
main.py
```

## **🔗 Additional Resources**  
- 📜 **[Official KvDeveloper GitHub Repo](https://github.com/novfenec/KvDeveloper)**
- 💬 **[Join the Discord Community](https://discord.com/invite/U9bfkD6A4c)**
- 🎥 **[YouTube Tutorials](https://youtube.com/@KvDeveloper)**

# **Next Steps**  
➡️ **[Getting Started →](#getting-started)**  