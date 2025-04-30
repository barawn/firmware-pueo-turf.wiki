This is the simple event testing flowchart procedure using the ``pueo-python`` / ``pueo-utils`` tools. Those should be considered the 'reference implementations', although for _right now_ the EventServer tools do not do any transmission checking like they're supposed to (neither does the
TURF register path, for that matter).

This procedure generates an event by masking off 3/4 TURFIOs, and then on the remaining TURFIO, generating a trigger with all the SURFs masked. The SURFs being masked is their **default** state - they need to be unmasked as part of the overall setup once things are running.

This example is split into two parts - setting up various registers, and setting up the event path. Both of these paths can be combined in the same Python setup, but they don't have to be (for instance the EventServer portions can be done in a C program and the register setup/event generation can be done in Python).

# Register setup

```
>>> from pueo.turf import PueoTURF
>>> from pueo.turfio import PueoTURFIO
>>> dev = PueoTURF(None, 'Ethernet')
# use TURFIO #0 for the source
>>> tio = PueoTURFIO((dev, 0), 'TURFGTP')
# program the system clock on the TURFIO
>>> tio.program_sysclk(tio.ClockSource.TURF)
# mask off the other TURFIOs
>>> dev.event.mask = 0b1110
# reset the event system
>>> dev.event.reset()
```

# The EventServer setup

```
>>> from EventTester import EventServer
>>> es = EventServer()
# open the interface and fill the acks. by default only allows 1 event in flight
>>> es.open()
```

# Triggering a TURFIO to generate an event (register path)

```
>>> tio.surfturf.write(0xC, 0x1)
```

# Reading out an event (event path)

```
>>> fragment_size = 1024
>>> frg = []
# just blindly assume everything goes okay for now
# we should check fragments as they come in and have a timeout and send a nack
>>> for i in range(449):
        frg.append(es.es.recv(fragment_size+8))
# acknowledge event once it's received
>>> addr = int.from_bytes(frg[0][0:4], 'little') >> 20
# make sure allow is set so another event will come through
>>> es.ackmsg(addr, 1)
```


