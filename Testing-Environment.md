FLUX Studio uses Nightwatch + Selenium to test software behavior.

## Setting up the environment
1. Download latest nwjs from http://nwjs.io, extract to your preferred path ( Tested version: v21.0 )
2. Make symbolic link of nwjs folder to flux-studio/_test. Eg:
`$> ln -s /your/path/to/nwjs /your/path/to/flux-studio/_test/nwjs`
3. Download selenium-server-standalone.jar from http://www.seleniumhq.org/download/, copy it to nwjs folder, rename it into selenium.jar ( Tested version: 3.3.0 )
4. Use terminal to travel to flux-studio/_test
5. Run the sample test.
`$> nightwatch -t nightwatch/googleTest.js`