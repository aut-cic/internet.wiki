# How AUT Internet system works?

Everything is handled by a MicroTik switch. It handles the login and the logout processes.
But where is the data? FreeRadius is a system to manage users' usage, their packages etc.
After login, the switch communicates with FreeRadius to count the users' usage.

This application only works as a frontend. It sends the login into the switch and then
use FreeRadius database to shows the users' status by directly querying the FreeRadius
database.

Backend consist of two parts which are written in python and available in [internet-core](https://github.com/aut-cic/internet-core).
