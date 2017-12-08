The "config" table in the database consists of key-value pairs that allow you to tweak the settings for the void server.
Here are the values you can set:

* turns_per_day -- How many turns each player gets per day
* base_carbon_price -- the base carbon price
* base_metals_price -- the base metals price
* base_plasma_price -- the base plasma price
* stock_unit,2000
* price_change_delay -- how long a price change takes to take effect in seconds
* buy_price_delta_per_unit -- the difference on average in buying price 
* point_loss_ship_destroy -- points lost for having a ship destroyed
* point_gain_ship_destroy -- points gained for destroying a ship
* point_gain_kill -- points gained for a kill
* point_loss_kill -- points lost for being killed
* escape_pod_nkey -- which ship type to use for an escape pod
* log_level -- which level of logging, with 0 being nothing and 5 being everything
* sentinels_per_sector -- maximum number of sentinels allowed in a sector
* hold_price -- the cost to add one hold to a ship
* sentinel_price -- the cost for a single sentinel
* missile_price -- the cost for a missile
* shield_price -- cost of a shield
* mine_price -- cost a mine
* tracker_price -- cost of a tracker
* mean_missile_dmg -- the average damage of a single missile
* missile_dmg_deviation -- standard deviation for missile damage
* sentinel_dmg_deviation -- standard deviation for missile damage
* mean_sentinel_dmg -- average damage done by a sentinel
* price_floor_multiplier -- the minimum price multiplier for a good
* price_cap_multiplier -- the maximum price multiplier to sell a good
* stock_recovery_minutes -- how  many minutes it takes for an outpost to recover a good
* idle_timeout_secs -- how long to wait for packets before dropping connection
