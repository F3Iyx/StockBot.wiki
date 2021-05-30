### StockBot_0.1.0
- opens Firefox
- leads the user through the login process to prevent time loss when a product is available
- accepts cookies to prevent malfunctions
- can check Amazon-links based on a text file
- sound output when product is available
- can buy products on amazon.de
- can react to possible differences in the buying process (either retries or calls the user with a sound)
- features a set maximum price as well as product count
- console output of everything important (with timestamps)

### StockBot_0.1.1
- separated classes for each shop
   - login during initialization (when the shop-object(browser) is initialized)
   - check(browser, link, maxPrice)-method to check different links
   - loop stays in the main-method
- improved file-reading-algorithm
   - stores data in lists
   - knows which link calls which webpage
   - maxPrice  can be configured with the links.txt file
- colored console output
- bugfixes & improved structure

### StockBot_1.1.0(release)
- optional sleeptime and therefore lower activity (to prevent high cpu usage)
- it figures out which OS you're running and therefore runs the correct OS-specific functions
- improved performance due to a better sound function
- runStockBot.exe included to be run on every Windows machine
- bugfixes