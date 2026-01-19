Testing my first GitHub commit for Base Builders & Founders Guild verification.# base-builder-check
Verification for Base Guild Builders role
nahi 
king
hai
kon sa Wala 
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract StoryToken is ERC20, Ownable {

    constructor()
        ERC20("Story Token", "IP")
        Ownable(msg.sender)
    {
        _mint(msg.sender, 1_000_000_000 * 10 ** decimals());
    }

    // Mint function (sirf owner)
    function mint(address to, uint256 amount) external onlyOwner {
        _mint(to, amount);
    }

    // Burn function (apna token burn)
    function burn(uint256 amount) external {
        _burn(msg.sender, amount);
    }
}
