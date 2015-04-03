Welcome to the of_selfContained wiki!

Packaging the data folder in the app:

    First you need to tell xCode to copy your /bin/data directory into your application bundle by adding a build    phase:

    1. Click on your project in the Project Navigator
    2. Select "Build Phases"
    3. Toggle open the "Run Script" section and paste in the following:
    cp -r bin/data "$TARGET_BUILD_DIR/$PRODUCT_NAME.app/Contents/Resources";
    Then tell your app where to find the data folder relative to itself within the bundle.

    Inside the setup method of your oF app:

    ofSetDataPathRoot("../Resources/data/");