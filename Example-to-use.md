1.	add several users to role 'contest-users'
	* owner create new role 'contest-users' by calling method `createRole('contest-users')`
	* owner (or some1 who can call `addMembers`) added users by calling method `addMembers(['<address>'])`
	* owner (or some1 who can manage role 'contest-users') added role to member by calling `addRoles(['<address>'],['contest-users'])`
	* now any1 who want view members of 'contest-users' can call method `getMembers(['contest-users'])` 
2. create sub-admins who can add several users to role 'escrow-users'
	*	owner create new role 'sub-admins' by calling method `createRole('sub-admins')`
	*	owner create new role 'escrow-users' by calling method `createRole('escrow-users')`
	*   owner allow role 'sub-admins' manage role 'escrow-users'  by calling `manageRole('sub-admins','escrow-users')`
	* owner added sub-admin 
		* call `addMembers(['<subadmin address>'])`
		* add role to sub-admin by calling `addRoles(['<subadmin  address>'],['sub-admins'])`
	* now sub-admin can added new escrow users
		* call `addMembers(['<address1>','<address2>','<address3>'])`
		* add role to user by calling `addRoles(['<address1>','<address2>','<address3>'],['escrow-users'])`
	* now any1 who want view members of 'escrow-users' can call method `getMembers(['escrow-users'])` 
3. how view which roles has user
	*	call `getRoles(['<user address>'])`
4. add user via invite (described in [issue](https://github.com/Intercoin/CommunityContract/issues/1))	
	* owner or admin who can add role 
		* generate message with format `<some string data>:<address of communityContract>:<array of rolenames (sep=',')>:<some string data>`. for example `AAAAA:0x0A098Eda01Ce92ff4A4CCb7A4fFFb5A43EBC70DC:judges,guests:BBBBBB`
		* sign message with own private key
		* so got message(`p`), messageHash(`pHash`), signature(`pSig`)
		* send `p` and `pSig` to recipeint (and maybe address of communityContract)
	* recipient 
		* generate own message with format `<address of R wallet>:<some string data>`. for example `0x5B38Da6a701c568545dCfcB03FcB875f56beddC4:John Doe`
		* so got message(`rp`), messageHash(`rpHash`), signature(`rpSig`)
		* send `pSig` and `rpSig` to X  (and maybe address of communityContract)
	* X call method invitePrepare(`pSig`,`rpSig`) at communityContract
	* Recipient 
		* check that invite was added in communityContract by calling method inviteView(`pSig`). Signature `rpSig` must match.
		* send `p`,`pSig`,`rp`,`rpSig` to X  (and maybe address of communityContract)
	* X call method inviteAccept(`p`,`pSig`,`rp`,`rpSig`) at communityContract
	* if all ok X will reimburced gas for this two transactions and Recipient will become a roles `judges,guests`
	* also 
		* X will get reward for using system. contract will send `REWARD_AMOUNT` eth. REWARD_AMOUNT is constant 0.001 eth.
		* Recipient will get replenish. contract will send `REPLENISH_AMOUNT` eth. REPLENISH_AMOUNT is constant 0.001 eth.
	
		