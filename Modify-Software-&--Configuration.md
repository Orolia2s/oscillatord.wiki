# Update Default GNSS Config

Default gnss configuration is in oscillatord in file _common/f9_defvalsets.c._
You may modify it there.
Do not forget to update _gnss_configuration/art-ublox-default-configuration.txt_ that is a text file that should reflect modifications in _common/f9_defvalsets.c_

Rebuild, restart oscillatord and make sure gnss-receiver-reconfigure is set to **true**.