Welcome to the UserGuideView wiki!
Add it in your root build.gradle at the end of repositories:

	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
Step 2. Add the dependency

	dependencies {
	        implementation 'com.github.mrchengwenlong:UserGuideView:v1.0.0'
	}