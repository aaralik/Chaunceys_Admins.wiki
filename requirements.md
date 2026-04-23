# RVTM Board Tests List

## Test 1.1

**Task:** Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1

**Steps:** 

Log out
* W1
* W2
* MGMT1
* Power off DC1

Log in

* W1
* W2
* MGMT1

And you should still be able to login with a domain account even when one of the DC machines are turned off!


***

