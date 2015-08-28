# Build

This project uses [Maven](https://maven.apache.org/)

**NOTE:** This project relies on the [RPG Toolkit 4.x Core Framework](https://github.com/rpgtoolkit/core). You must clone, build, and install that project into your local Maven repository. The project is not currently available in a separate Maven repository.

# Example

    git clone https://github.com/rpgtoolkit/core.git rpgtoolkit-core
    git clone https://github.com/rpgtoolkit/engine.git rpgtoolkit-engine
    cd rpgtoolkit-core
    mvn build
    mvn install
    cd ..
    cd rpgtoolkit-engine
    mvn build



    
