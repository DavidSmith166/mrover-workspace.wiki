Setup (Note: no git in vagrant)
1. `git clone https://github.com/umrover/mrover-workspace.git`
2. `git remote add David https://github.com/DavidSmith166/mrover-workspace.git`
3. `git checkout -b simulation_test`
4. `git fetch David`
5. `git reset --hard david/SensorFusion_W19`

Simulation
1. vagrant ssh
1. Open four terminals. CD to mrover-workspace on three of them (T1, T2, T3), and mrover-workspace/onboard/filter on the 
   other one (T4).
2. Run "sudo ./jarvis build onboard/filter" in T1, "sudo ./jarvis build simulators/filter" in T2, and "./jarvis build 
   lcm_bridge/server" in T3.
3. IN ORDER, run "./jarvis exec lcm_bridge/server" in T3, "sudo ./jarvis exec onboard/filter" in T1, and "sudo ./jarvis 
   exec simulators/filter" in T2.
4. Once T2 finishes running and shows the continue option, run "python3 -m tools.plotter filterSim" in T4 to see the paths 
   generated.
5. After saving logs and plots to external directories as desired, run "yes | rm logs/*" in T4 to clear logs.
6.
   * a) Input 'y' into T2 in order to re-send the same simulation over LCM. This is particularly useful when tuning filter 
        parameters. Before continuing, make sure to clear logs and re-build onboard/filter in T1 with new parameters.
   * b) Input 'n' into T2 to finishing simulating. Ctrl+C out of T1 and T3.


Troubleshooting
1. `sudo ./jarvis implode`
2. `./jarvis`