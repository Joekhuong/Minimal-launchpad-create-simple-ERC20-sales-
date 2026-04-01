# Minimal-launchpad-create-simple-ERC20-sales-
Minimal launchpad (create simple ERC20 sales)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";

contract Launchpad {
    struct Sale {
        IERC20 token;
        uint256 rate;
        address owner;
    }

    Sale[] public sales;

    function createSale(address t, uint256 rate) public {
        sales.push(Sale(IERC20(t), rate, msg.sender));
    }

    function buy(uint256 id) public payable {
        Sale memory s = sales[id];
        uint256 amount = msg.value * s.rate;
        s.token.transferFrom(s.owner, msg.sender, amount);
    }
}
