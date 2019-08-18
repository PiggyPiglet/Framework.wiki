There are two kinds of registerables in RPF, Startup Registerables, and Shutdown Registerables. Respective guides for each are below:

[Startup Registerables](https://github.com/PiggyPiglet/Framework/wiki/Startup-Registerables)<br/>
[Shutdown Registerables](https://github.com/PiggyPiglet/Framework/wiki/Shutdown-Registerables)

### Registering
Unlike everything else in RPF, registerables have to be manually referenced. This is due to the fact that often registerables need to be executed in a specific order, and such a thing can't be guaranteed when auto finding and registering things.

To register them is extremely simple, you do it in your FrameworkBuilder, using the startup and shutdown methods. Remember, the order you input the classes, is the order they'll be ran in.