# Simple-Subscription-Service
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SubscriptionService {
    mapping(address => uint256) public subscriptionEnd;
    uint256 public monthlyFee = 0.01 ether;

    function subscribe() public payable {
        require(msg.value == monthlyFee, "Incorrect fee");
        if (subscriptionEnd[msg.sender] < block.timestamp) {
            subscriptionEnd[msg.sender] = block.timestamp + 30 days;
        } else {
            subscriptionEnd[msg.sender] += 30 days;
        }
    }

    function isActive(address user) public view returns (bool) {
        return subscriptionEnd[user] > block.timestamp;
    }

    function extendSubscription() public payable {
        subscribe();
    }
}
