PAT

1st you must make the nat pool "ip nat pool (name) (start ip) (end ip) (netmask)
2nd configure access list "access-list (number) permit (source_address) (wildcard mask)
3rd configure pat "ip nat inside source list (access_list number) pool (pool name) overload"

Check its working with "sh ip nat translation"

-----------------------------------------------------------------------------------------
Static Nat
first run "conf t"

then run "ip nat inside source static (local address) (global address)

verify its working "sh ip nat translation"