For the purposes of demonstrating the future features of Schnorr and Taproot to the Bitcoin developer community, we have developed an extended Python library on top of Pieter Wuille's Taproot Bitcoin Core branch, which provides classes and methods to build more sophisticated Taproot transactions and various advanced Schnorr signature schemes.

Our taproot/schnorr library is an extension of the Bitcoin python test framework, located in an experimental taproot bitcoin branch. You will find the current build in the [Optech Bitcoin Taproot Branch](https://github.com/bitcoinops/bitcoin/tree/optech-taproot). Please clone and build the bitcoind binary with taproot support before continuing.

![fct_test_library](files/taproot_library_introduction0.jpg)

*Note: This Library build is intended for demonstrative and educational purposes only.*


## 1. Functional Test Library

An easy way to import the desired library modules from the Bitcoin repository to an external python project is to add the full path of the bitcoin functional test directory to your path variable. Remember this should be the path to the [Optech Bitcoin Taproot Branch]().

```python
import sys
sys.path.insert(0, "/full path to .../bitcoin/test/functional")
```
Now we can import any type of class from the Bitcoin Core Test framework and use them locally.

```python
from test_framework.key import ECKey, ECPubkey

private_key = ECKey()
private_key.generate()
public_key = private_key.get_pubkey()

print(private_key.get_bytes().hex())
print(public_key.get_bytes().hex())

# '9479b1b2e6e811c0e834a4772d54e1c97c9283d1867bd9766a918b26a192594d'
# '02325b36ca3bab32f1e79f4ea3a4d6ea92d6c89044d54b487e787fd59adb2d1e97'
```

## 2. Functional Test Wrapper

![test_wrapper](files/taproot_library_introduction1.jpg)

We have added a convenience class called the TestWrapper the Taproot Bitcoin branch. The TestWrapper essentially manages rpc and bitcoind processes for you during its lifetime, so you can conveniently access rpc methods of the underlying nodes. The `setup()` initiates the daemon processes and temporary data and logging directories.

```python
from test_framework.test_wrapper import TestWrapper

test = TestWrapper()
test.setup()

# TestFramework (INFO): Initializing test directory /var/folders/.../bitcoin_func_test...
```
We can now access the rpc methods of all bitcoind nodes managed by the TestWrapper object. This includes validation, wallet and mining functionality.

```python
test.nodes[0].getmempoolinfo()

# {'size': 0, 'bytes': 0, 'usage': 0, 'maxmempool': 300000000, 'mempoolminfee': Decimal('0.00001000'), 'minrelaytxfee': Decimal('0.00001000')}
```
Shutdown or destruction of the TestWrapper object will terminate all underlying bitcoind processes and delete temporary folders.

```python
test.shutdown()

# TestFramework (INFO): Stopping nodes
# TestFramework (INFO): Cleaning up /var/folders/.../bitcoin_func_test... on exit
```

## 3. Example: Creating and Broadcasting a Schnorr Transaction.

As an introductory example to the library, we provide an example of spending a simple taproot output with a Schnorr signature. We will refer to this as a Schnorr transaction, as we are not committing a taproot to the output pubkey. However, to the observer, it will be indistinguishable from an output which has a tweaked pubkey.

**Generating Coins for the Bitcoin Wallet**

We begin by generating UTXO's which we can later spend with manually-written transactions. We begin by generating several blocks and directing the coinbase utxo's to the local bitcoin core wallet.

```python
test = TestWrapper()
test.setup()

test.nodes[0].generate(101)
balance = test.nodes[0].getbalance()
print('Balance:', bal)

# TestFramework (INFO): Initializing test directory /var/folders/.../bitcoin_func_test...
# Balance: 50.00000000
```
We can now send these 50 coins to any address from the `test.nodes[i].sendtoaddress()`/`.sendmany()` rpc interface.

**Sending funds TO a Segwit V1 Output**

Let us build a simple v1 segwit output. Let us first generate a set of key pairs.

```python
from test_framework.key import ECKey, ECPubKey

sec = ECKey()
sec.generate()
pubkey = sec.get_pubkey()
```

We can now create our taproot output with our previously generated public key. The version segwit output which features taproot & schnorr consists
of `[01][00/01 + Pubkey_x_coordinate]`. In this version 1 of segwit, the witness programm is simply a 33B public key, with the public key y-coordinate oddness being represented by the least significant bit of the first byte. We use a convenience method to derive a segwit address which encodes our output.

```python
from test_framework.address import program_to_witness

pubkey_data = pubkey.get_bytes()
pubkey_data_v1 = bytes([pubkey_data[0] & 1]) + pubkey_data[1:]
segwit_address = program_to_witness(1, pubkey_data_v1)
print('Segwit address:', segwit_address)

# Segwit address: bcrt1pqyxknmvgmf6tc6dnukkcqfukzrua43mhxqxvxnuduzw3qsuekqgnwtym7up
```
Let us now send wallet funds generated from the mined blocks to this address with the `sendtoaddress` rpc command. After sending our desired amount to the segwit address from the bitcoin wallet and rpc interface, we must reconstruct the transaction signed by the wallet. We do this by requesting the raw transaction hex string from the bitcoin node, and deserializing the transaction hex locally into our `CTransaction` object.

```python
from test_framework.messages import CTransaction
from io import BytesIO


txid = test.nodes[0].sendtoaddress(segwit_address, balance / 100000)
tx_hex = test.nodes[0].getrawtransaction(txid)

tx = CTransaction()
tx.deserialize(BytesIO(bytes.fromhex(tx_hex)))
tx.rehash()

# Check if the transaction was correctly deserialized.
assert(txid == tx.sha256.to_bytes(32,'big').hex())
```
It is convenient to reconstruct this funding transaction locally after instructing the wallet to send it, since we can now easily refer to its output(s) when spending it in the next step.

**Sending funds FROM a Segwit V1 Output**

Let us know spend our segwit output back to the bitcoin core wallet with a Schnorr signature. We must first, however, determine which of the outputs from the funding transaction, since there is a change output generated by the wallet, which has a random index generated by the core wallet to improve coin privacy.

```python
from test_framework.script import CScript, OP_1

index = 0
outputs = tx.vout
output = outputs[index]
while (output.scriptPubKey != CScript([OP_1, pubkey_data_v1])):
    index += 1
    output = outputs[index]
output_value = output.nValue
```

We then can begin to build the transaction which sends the amount in this output back to the wallet.

```python
from test_framework.messages import COutPoint, CTxIn, CTxOut

# Construct Schnorr Transaction.
tx_schnorr = CTransaction()
tx_schnorr.nVersion = 1
tx_schnorr.nLockTime = 0
outpoint = COutPoint(tx.sha256, index)
tx_schnorr_in = CTxIn(outpoint = outpoint)
tx_schnorr.vin = [tx_schnorr_in]

# Generate new Bitcoin Core wallet address.
dest_addr = test.nodes[0].getnewaddress(address_type="bech32")
scriptpubkey = bytes.fromhex(test.nodes[0].getaddressinfo(dest_addr)['scriptPubKey'])

# Determine minimum fee required for mempool acceptance.
min_fee = int(test.nodes[0].getmempoolinfo()['mempoolminfee'] * 100000000)

# Complete output which returns funds to Bitcoin Core wallet.
dest_output= CTxOut(nValue=output_value-min_fee, scriptPubKey=scriptpubkey)
tx_schnorr.vout = [dest_output]
```

Finally, we sign the transaction and construct the witness, which is simply a stack with a single Schnorr signature `[sig]`.

```python
from test_framework.script import TaprootSignatureHash
from test_framework.messages import CScriptWitness, CTxInWitness

# Sign transaction with Schnorr.
hash_types = [0,1,2,3,0x81,0x82,0x83]
sighash = TaprootSignatureHash(tx_schnorr, [output], hash_types[0])

# Note: Any non-sighash-ALL Schnorr signatures requires
# the hash_type appended to the end of signature.
sig = sec.sign_schnorr(sighash)

# Construct transaction witness.
witness = CScriptWitness()
witness.stack.append(sig)
witness_in = CTxInWitness()
witness_in.scriptWitness = witness
tx_schnorr.wit.vtxinwit.append(witness_in)

# Serialize Schnorr transaction for broadcast.
tx_schnorr_str = tx_schnorr.serialize().hex()

# Test mempool acceptance.
print(test.nodes[0].testmempoolaccept([tx_schnorr_str]))

# [{'txid': '6b6087367d5cdb045576dd33d982f043bc1b00b7f99491ae65b669f52fdcf13c', 'allowed': True}]
```

Congratulations, you have now signed and broadcast a Schnorr Transaction in Bitcoin!
