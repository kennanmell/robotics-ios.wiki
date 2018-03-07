# How to run this app

1. `ssh` into attu (specific attu)
2. clone this repo
3. run `python robotics_server.py 5000` (or some other port)
4. wait for it to say "running server"
5. `ssh` into `astro` (or `shimada` for sim)
6. make sure the repo is up to date there too
7. run `python server_ros_bridge.py attu3.cs.washington.edu 5000` (again, you can use a different port)
8. wait for it to say "paired with server"
9. (for pressure sensitivity) run `python pressure_client.py attu3.cs.washington.edu:5000`