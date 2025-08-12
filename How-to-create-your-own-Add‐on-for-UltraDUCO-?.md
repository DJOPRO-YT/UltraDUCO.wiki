# 🧩 how to create a functional Add-on for UltraDUCO ?

> [!NOTE]
> **UltraDUCO** comes with an Add-on preinstalled located at the `UltraDUCO/Addons` which is called `liteminer.py`, You can use it as an example to create you own plugin !

1. As we said on the previous [page](https://github.com/DJOPRO-YT/UltraDUCO/wiki/How-UltraDUCO-Miner-Works-%3F), the Add-ons are just simple python codes located on the `Addons` directory, so we just need to create a new python file with any name you want !
2. We know that [Duino-Coin](https://github.com/revoxhere/duino-coin) Algorithm (which is known as DUCO-S1) uses SHA1 cryptographic hash, so we need to import a library that support SHA1 hashing like `hashlib` that will be used in this example !
```python
import hashlib
```
3. Also we need to calculate the hashrate by using a library like `time` which will be used in this example !
```python
import time
```
4. And we have also said in the previous [page](https://github.com/DJOPRO-YT/UltraDUCO/wiki/How-UltraDUCO-Miner-Works-%3F) that every Add-on needs only one function to work which is `Mine()` which will receive throught its arguments 3 variables !
```python
def Mine(prehashed,beg_re,diff):
    # prehashed => the hash that will be used for the comparison
    # beg_re => is the first string that comes on the full string before it is hashed
    # diff => difficulty of the Job

```
5. Now , we need to do a code to find the result (which is the nonce), but first, we need to know how DUCOS1 Algorithm works.
- **DUCOS1** is the Algorithm used to find the nonce for each Requested Job, and here is a diagram on how it works !
<img width="1050" height="500" alt="image" src="https://github.com/user-attachments/assets/589ed066-932d-4af3-aece-ce1a8219f6d5" />