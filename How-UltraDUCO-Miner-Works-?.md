# 💡 How UltraDUCO Miner Works ?
- **UltraDUCO** is built with a multi python code, think of the main program as a coordinator: it doesn’t do all the work itself — instead, it imports and controls specialized modules (Requester/Miner/...) and making them work together as one complete miner, this is what makes **UltraDUCO** modular and makes it compatible with Add-ons !

# 🧐 So, How does the Add-ons for UltraDUCO works ?
- The add-ons for the **UltraDUCO** are just simple python code that has only one required function which is called `Mine()` and it will be used by the **UltraDUCO** main system to Mine and get the correct nonce !