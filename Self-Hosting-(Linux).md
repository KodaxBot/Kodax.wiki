# Disclaimer
There are currently **no pre-built releases**, therefore Kodax needs to be compiled on *your machine*.

# Requirements
To run Kodax on Ubuntu, these packages need to be installed.
* OpenJDK 8
* Git

# Installing
```
# Clone
git clone https://github.com/KodaxBot/Kodax.git Kodax
cd Kodax

# Build
bash gradlew build
cp build/libs/*-all.jar bot.jar

# Run
java -jar bot.jar -c config.json
```

# Done!
When you have compiled Kodax, you'll need to create a config file to set up the bot.
Please read the article [here](https://github.com/KodaxBot/Kodax/wiki/Configuring) for more details.