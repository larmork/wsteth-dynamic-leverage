# Dynamic-leverage wstETH/WETH looping on Morpho Blue

A backtest on [fractal-defi](https://github.com/Logarithm-Labs/fractal-defi) 1.4.0
of a looping strategy on the Morpho Blue wstETH/WETH market with LLTV 94.5%
(`0xd0e50cdac92fe2172043f5e0c36532c6369d24947e40968f34a5e8819ca9ec5d`), whose leverage follows the spread between
the Lido staking APR and the WETH borrow rate. It is compared with WETH supply, holding wstETH, static leverage and the
optimiser of Baude, Danos and El Khalloufi (arXiv:2601.14005).
