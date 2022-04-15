# Account preparation

<p align="justify">The script <code>publickey_creation.py</code> creates a tz1 Tezos implicite account address.</p>

<p align="justify">The created account address can be used to send Tezos to it. But an amount of Tezos cannot be send from this Tezos address back to another Tezos address. A delegation of the balance of this account to a baker is also not possible.</p>

# Account activation

<p align="justify">The script <code>reveal_key.py</code> activates an existing tz1 Tezos implicite account address.</p>

<p align="justify">After the reveal key operation the implicite account address is full usable (see also To-Do).</p>

# To-Do

<p align="justify">I have to check if a reveal key operation can be performed on an empty account. Last time I had already 0.275 Tezos in the created account before I figured out that the reveal key operation is necessary.</p>
