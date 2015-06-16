# Build

This project uses [Maven](https://maven.apache.org/)

**NOTE:** This project relies on the [RPG Toolkit 4.x Core Framework](https://github.com/rpgtoolkit/core). You must clone, build, and install that project into your local Maven repository. The project is not currently available in a separate Maven repository.

# Example

You will require **Maven 3** and **Git** on your PATH.

    git clone https://github.com/rpgtoolkit/core.git rpgtoolkit-core
    git clone https://github.com/rpgtoolkit/engine.git rpgtoolkit-engine
    cd rpgtoolkit-core
    mvn build
    cd ..
    cd rpgtoolkit-engine
    mvn build



    
