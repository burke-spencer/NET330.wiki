Enter Config MODE

(router ospf *#*)

Define Area

network (IP) (wildcard mask) area (#)

Assign ID

router-id (address)

-------------------------------------------------------------------------------------------------------'

Verify OSPF is working

1st "sh ip ospf neighbor"

2nd "sh ip route ospf"

3rd "sh ip ospf interface"

---------------------------------------------------------------------------------------------------------
BGP

1st do "router bgp (#)"

2nd do "bgp router-id (id)"

3rd establish relationships "neighbor (IP) remote as (#)"

4th CHeck that its working "sh ip bgp summary" "sh ip route"

