# kivy-android
Project repository for building Android applications with kivy conforming to PEP 738

Creating an Android app involves using a pyproject.toml file that states all your project's dependencies.

This projects aims to provide a universal build mechanism that simply involves reading the configuration file (pyproject.toml) and creating a lock file. The project would be executed by using pre-built wheels for creating the application rather than relying on Recipies, thereby improving the build time and process.

The final procedure simply involves bundling the resources and assets together using Gradle in order to create an APK/AAB.
