# DoWhile.sol
DoWhile.sol
pragma solidity ^0.8.20;
contract DoWhile {
    function sum(uint n) public pure returns(uint){
        uint i=1;
        uint s;
        do{
            s+=i;
            i++;
        }while(i<=n);
        return s;
    }
}
