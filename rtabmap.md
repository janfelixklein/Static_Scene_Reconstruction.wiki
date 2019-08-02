# Karis rtabmap related parameters

* 2 types of camera types to choose from: RGB-D and Stereo
* 2 types of visualization: rtabmapviz and rviz
* 2 Modes, localization only etc. 



## Nodes
### rtabmap
* Parameters:   
`~subscribe_depth` - (bool, default: "true"), enable subscription to depth image topic   
`~subscribe_scan` -  (bool, default: "false"), enable subscription to laser frame topic  

* Additional, optional arguments (used e.g. to remap topics)         
`~scan_topic` -  (string, default: "/scan"), topic on which laser messages are streamed  

* Input topics:  
`\odom` ([nav_msgs/Odometry](http://docs.ros.org/api/nav_msgs/html/msg/Odometry.html)) - required if parameter `~subscribe_depth` or `~subscribe_stereo` is true and `~odom_frame_id` is not set  
`\scan`  ([sensor_msgs/LaserScan](http://docs.ros.org/api/sensor_msgs/html/msg/LaserScan.html)) -  if parameter `~subscribe_scan` is set to true  

`\tf`

     




3 nodes are started:

