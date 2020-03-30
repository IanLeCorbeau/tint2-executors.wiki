![](https://github.com/I-LeCorbeau/tint2-executors/blob/master/.previews/network_up.png)&nbsp;&nbsp;&nbsp;&nbsp;![](https://github.com/I-LeCorbeau/tint2-executors/blob/master/.previews/network_down.png)

Bash script for network located [here](https://github.com/I-LeCorbeau/tint2-executors/blob/master/network)

Sample executor:

<pre><code>  
#-------------------------------------
# Executor 3
execp = new
execp_command = ~/.config/tint2/executors/network
execp_interval = 2
execp_has_icon = 1
execp_cache_icon = 1
execp_continuous = 0
execp_markup = 0
execp_lclick_command = nmcli con up id "$(nmcli -t -f name c)" && notify-send "$(nmcli -t -f name c) Connected"
execp_rclick_command = nmcli con down id "$(nmcli -t -f name c)" && notify-send "$(nmcli -t -f name c) Disconnected"
execp_mclick_command = 
execp_uwheel_command = 
execp_dwheel_command = 
execp_font = Sans 10
execp_font_color = #ffffff 100
execp_padding = 5 0
execp_background_id = 2
execp_centered = 0
execp_icon_w = 24
execp_icon_h = 24  </code></pre>