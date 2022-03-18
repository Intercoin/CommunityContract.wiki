* deploy ControlContract with address of community contract
* for example we want to execute transaction that mint 10 ERC20 tokens to `<address 1>` for example `0xea674fdde714fd979de3edf0f56aa9716b898ec8`.
    * allow <address 2> with "role2" to invoke and allow <address 3> with "role3" to endorse such transactions calling method `addMethod` with params:<br/>
    tokenAddr = '<erc20 token>'<br/>
    method = '40c10f19' //// first 4 bytes of the Keccak hash of the ASCII form of the signature 'mint(address,uint256)' see https://solidity.readthedocs.io/en/latest/abi-spec.html#examples<br/>
    invokeRoleName = 'role2'<br/>
    endorseRoleName = 'role3'<br/>
    minimum = 1<br/>
    fraction = 1<br/>
    * user <address 2> try to invoke calling `invoke('<erc20 token>', '40c10f19','000000000000000000000000ea674fdde714fd979de3edf0f56aa9716b898ec80000000000000000000000000000000000000000000000008ac7230489e80000',1,1)`.  it will emit event `OperationInvoked(invokeID)`
    * user <address 3> with "role3" try to endorse this transaction by `invokeID`
    * alternative to calling method `endorse` is send eth directly to contract with value `invokeIDWei` announced in event `OperationInvoked`
    * if count of endorsed people will be more than M=(max(minimum,  memberCount * fraction/1e10)) then transaction will be executed
* about ownership<br/>
    ControlContract have the one owner as usual contract. This owner can specify who can invoke and endorse to execute transactions that will be executed on behalf of the contract. 
    This is indicated in the initialization method: like one group#1 with two roles: who can invoke and who can endorse transactions. 
    The owner can specify several such groups. For example <br/>
    <pre>
    [
        [invokeRole#1Group1,endorseRole#2Group1],
        [invokeRole#3Group2,endorseRole#4Group2],
        ...,
        [invokeRole#5GroupN,endorseRole#6GroupN]
    ] 
    </pre>
    As soon as group1 is not active(didn't send any transaction to contract through 30 days) then Group2 becomes as new owner and can send transactions. And so on until groups is not ended. Last in the list cannot lose ownership  if time expires.   
    But each group can restore ownership by sending a control transaction or any valid transaction (call / confirm), and if the current owner is the group in the list AFTER by order.   
    For example: in the list [group1,group2,GROUP3,group4,group5], where group3 is a current owner. group1,group2 - can regain, but group4,group5 - can't   
    