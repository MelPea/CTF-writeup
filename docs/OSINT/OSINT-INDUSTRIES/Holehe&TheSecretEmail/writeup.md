# HOLEHE & THE SECRET EMAIL

**Platform:** OSINT Industries | **Category:** OSINT

## Challenge Description:

You are investigating the origins of a popular OSINT tool used to pivot from email addresses to online accounts: **Holehe**.

Your mission is to trace back the *very first appearance* of the creator’s email address online and determine **the exact date** it was created.

#### Objective

Using open-source intelligence only, find:

1. The creator of Holehe
2. The public email address used for Holehe
3. The exact creation date of this email address

The final flag must be based **only** on this date.

---

## Step 1: The Creator of Holehe

Using an exact-match search (`"holehe"`), I located Github repository of Holehe.

[https://github.com/megadose/holehe](https://github.com/megadose/holehe)

Not only we identified the creator's username which is **megadose** but also his email address listed on **README**.

**[megadose@protonmail.com](mailto:megadose@protonmail.com)**

![](./images/2026-11-28-09-20-32-image.png)

## Step 2: Finding the Date

**Proton Mail** is a privacy-based email service which does not display account date of creation directly.

However, you can find the date by using **PGP public key**.

!!! info "**PGP** (Pretty Good Privacy)"

    Pretty Good Privacy (PGP) is a cryptographic system used to encrypt, decrypt, and digitally sign messages, emails, files, and storage drives.

PGP has two keys, Public Key & Private Key. Public Key is for your contacts to encrypt their messages for you while private key is for decrypting incoming messages they sent.

![](./images/ga-mft-open-pgp-diagram-2021.png)

*Image source: [Open PGP Encryption Tool](https://www.goanywhere.com/products/goanywhere-mft/encryption/open-pgp)*

Proton Mail use PGP for end-to-end encryption and normally generates a PGP key when the account is created and publishes via Web Key Directory protocol.

As i said, PGP public key is meant to be for public so Proton Mail acts as a keyserver allowing other email programs to get the key for use.

On the official site about generating key ( https://proton.me/support/download-public-private-key#generating-keys ) showing how you can download your own public key or someone else's with this link: 

```
https://mail-api.proton.me/pks/lookup?op=get&search=[replacehere@protonmail.com]
```

This link provides you `pubkey.asc` as the public key of [replacehere@protonmail.com] that you can inspect with `gpg` (GnuPG).

---

Today I'm introducing the tool for this, **Prot1ntelligence**

[https://github.com/C3n7ral051nt4g3ncy/Prot1ntelligence](https://github.com/C3n7ral051nt4g3ncy/Prot1ntelligence)

**Prot1ntelligence** is a Python script for finding intelligence on Protonmail users.

This tool's feature **(the protonmail has to be exist)**:

- **Confirm** if the custom domain uses Protonmail

- **Provide** you with PGP key creation date and time

- **Provide** the Key Encryption Type: RSA or ECC (Curve25519)

- **Get** PGP Key information + creation date and time for any protonmail email address

---

After you install the tool, run it with python and the email of creator as the input:

`python protintel.py`

![](./images/2026-11-28-09-52-11-image.png)

Output:

```
This is a Protonmail address.
PGP Key Date and Creation Time: 2021-01-14 09:41:06 UTC
Encryption Standard : ECC Curve25519
```

Now we get a flag for this challenge 

<details>
<summary>Click to reveal Flag</summary>

OSINT{14-01-2021}

</details>

---

## Key Learning:

- PGP (Proton Mail auto-generates public & private keys on signup and exposes the public one via WKD)

- Prot1ntelligence (tool for finding intelligence on Proton Mail)

---

## References

- **Challenge:** [OSINT Industries - Holehe & The Secret Email](https://ctf.osint.industries/challenges#HOLEHE%20&%20THE%20SECRET%20EMAIL-2)
- [Holehe (GitHub)](https://github.com/megadose/holehe)
- [Prot1ntelligence (GitHub)](https://github.com/C3n7ral051nt4g3ncy/Prot1ntelligence)
- [How to download your public and private keys](https://proton.me/support/download-public-private-key#generating-keys)
- [Open PGP Encryption Tool](https://www.goanywhere.com/products/goanywhere-mft/encryption/open-pgp)
