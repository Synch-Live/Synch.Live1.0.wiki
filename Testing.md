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

This test consists of chaotic blinks for 25 seconds which slowly align
themselves until they sync. Then they keep on blinking periodically for
another 100 seconds.

    ansible-playbook test_lights.yml -t start -f 10

#### Stop

To turn off all LEDs blinking and remove cronjob

    ansible-playbook test_lights.yml -t stop -f 10