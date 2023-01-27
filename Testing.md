## Testing the Synch.Live player hats

The `dev-test` branch contains the basic code and minimum Ansible config to
run various stress tests or sync tests on the players.

> TODO this branch needs to be merged into `main` and testing made part of the deploy pipeline.

### Stress test

This runs stress on each player while it logs `coretemp`. Run as

    ansible-playbook -f 10 -t stress test.yml

### Battery test

This turns on all LEDs at maximum brightness on the hat, and attempts to
use a Python socket to connect to and listen on a simple webserver hosted
with Netcat (`nc`) on port 65432. 

    nc -p 65432 
    ansible-playbook -f 10 -t battery test.yml

### Sync test
#### Start

This test consists of chaotic blinks for several seconds which slowly align
themselves until they sync. Then they keep on blinking periodically in phase
for another few seconds.

The script sets up a `cron` job to start `mockloop.py` at exactly the same
time on the hats. `mockloop.py` decrements the randomness in the blinks by
0.1 seconds every several blinks, until the randomness reaches 0. If the
clocks are synchronised, then the blinks should be in sync at this point.

    ansible-playbook test_lights.yml -t start -f 10

#### Stop

To turn off all LEDs blinking and remove `cron` job:

    ansible-playbook test_lights.yml -t stop -f 10