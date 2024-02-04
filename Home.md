# Welcome to the LoRD wiki!

**LoRD**, short for **Lo**cate **R**econnection **D**istribution, is a toolkit designed to identify the locations and structures of 3D magnetic reconnection within discrete magnetic field data.

**LoRD** contains three main functions (for now), namely, **ARD** (Analyze Reconnection Distribution), **ANP** (Analyze Null Points), and **APNP** (Analyze Projected Null Points).

**ARD** locates the grids undergoing reconnection without null points and also recognizes the local configurations of reconnection sites.

**ANP** locates and classifies the 3D null points based on the theory by Parnel et al. 1996.

**APNP** analyzes the 2D neutral points projected on a plane near a cell which can be defined by users (please don't use this function unless you know its details!).

* [Installation](https://github.com/RainthunderWYL/LoRD/wiki/Installation)
* [ARD](https://github.com/RainthunderWYL/LoRD/wiki/ARD)
* [ANP](https://github.com/RainthunderWYL/LoRD/wiki/ANP)

# Citations

Please cite the papers listed below for scientific usage:
1. Yulei Wang, Xin Cheng, Yang Guo, Jinhan Guo, and Mingde Ding, A Method for Determining the Locations and Configurations of Magnetic Reconnection within 3D Turbulent Plasmas, 2023. [Paper URL](http://dx.doi.org/10.1051/0004-6361/202347564)

2. Yulei Wang, Xin Cheng, Yang Guo, Jinhan Guo, and Mingde Ding 2024 LoRD: Locate Reconnection Distribution, version 1.00, Astrophysics Source Code Library ascl:1305.002. [ASCL URL](https://ascl.net/2401.014)