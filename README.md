# Seedless Bitcoin MPC Signer for Dabao

**A Bitcoin signer with no seed phrase, on the open-hardware Baochip-1x Dabao board.** Built by
[BlocksIndia](https://blocksindia.com/) for the Dabao Open Hardware Hackathon.

One signing key is split into Shamir secret shares, held by Dabao boards and a browser. Any two shares
sign together; one alone can do nothing. The shares are made by the parties together, so the whole key
never exists anywhere: not while it is created, and not while it signs.

* **Remote signing:** the second signer can be in another place, approving on their own board.
* **Key rotation:** move the coins to a fresh key, without the whole key ever being in one place.
* **Proven on Bitcoin's test networks:** [a key rotation payment on Testnet4](https://mempool.space/testnet4/tx/5496c10e3d38954b2c12cee7f55f0b87a2e1b6a0b14a16d847c86388ec6deec1), signed by two boards.

| | |
|---|---|
| **Demo video** | <https://www.youtube.com/watch?v=FEhZwUaNty0>: 9 minutes on two real Dabao boards (signing, remote signing, a Signet payment, key rotation) |
| **Try it** | <https://dabao.blocksindia.com/mpc.html>: a one-minute walkthrough runs without boards |
| **How it works** | [dabao-app-eth-burner/README.md](dabao-app-eth-burner/README.md) |
| **Firmware** | [0.14.0 for a board with a display](https://github.com/BlockIndia-LLC/dabao-bitcoin-mpc-signer/releases/tag/shared-key-v0.14.0-display), [0.14.0 for a bare board](https://github.com/BlockIndia-LLC/dabao-bitcoin-mpc-signer/releases/tag/shared-key-v0.14.0-plain) |

Test networks and test money only. Not audited. Not post-quantum.

![A signature is only as trustworthy as the silicon that makes it. That silicon should be something you can inspect.](dabao-app-eth-burner/docs/03-quote.png)

## Where this comes from

This repository is a fork of [btchip/ethereum-app](https://github.com/btchip/ethereum-app), the
Universal Ethereum Signer. The first signer for a bare Dabao (version 0.1.0: firmware, USB protocol and
Python client) and the shared `common-eth-signer` library are btchip's work. BlocksIndia added touch to
confirm, the split into two programs, the sealed keystore, the Bitcoin MPC signer with its display, light,
buttons and key rotation, and the web pages. The original README follows.

---

# Universal Ethereum Signer

The Universal Ethereum Signer is a reference implementation for Ethereum hardware signers. 

This monorepo is opinionated towards Rust and feature rich ("Mb RAM class") embedded multi applications Operating Systems, reuse of existing well maintained libraries (such as [alloy](https://alloy.rs/)), and development fully driven by automatic programming.

## common-eth-signer 

This crate contains abstractions of the different Ethereum primitives needed for a wallet

It has no dependencies on the underlying Operating System

## keyos-app-eth-signer

An implementation of the signer for [Foundation](https://foundation.xyz/) Passport Prime for KeyOS

In this version the signer is airgapped using [ERC-4527](https://github.com/ethereum/ercs/blob/master/ERCS/erc-4527.md) QR codes and implements [Verifiable Signing](verifiable_signing/README.md) using [ERC-8213](https://erc8213.eth.limo/) - it has no dependencies whatsoever on any external data source.  

Future versions will implement different bearers and optionally [Clear Signing](https://clearsigning.org/), with additional third party dependencies

## dc34-app-eth-signer

An implementation of the signer for the [Xous microkernel](https://github.com/betrusted-io/xous-core) running of the [Def Con 34 badge](https://defcon.org/34b/) (baosec-lite)

In this version the signer is airgapped using [ERC-4527](https://github.com/ethereum/ercs/blob/master/ERCS/erc-4527.md) QR codes and implements [Verifiable Signing](verifiable_signing/README.md) using [ERC-8213](https://erc8213.eth.limo/) - it has no dependencies whatsoever on any external data source.  

Future versions will implement different bearers and optionally [Clear Signing](https://clearsigning.org/), with additional third party dependencies

## dabao-app-eth-burner

A burner signer for the [Xous microkernel](https://github.com/betrusted-io/xous-core) on a bare dabao (no screen): a random seed is created on the first boot from the chip TRNG, and every request received over USB HID is signed at once, without review. For test networks and small amounts only; see its [README](dabao-app-eth-burner/README.md)

## Security

See [SECURITY.md](SECURITY.md) for up to date information

At this time, this project has not yet been audited by a dedicated human. Use only with assets you can afford to lose.  
