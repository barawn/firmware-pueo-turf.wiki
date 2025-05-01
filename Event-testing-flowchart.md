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

# Nacking an event

If a fragment from an event is missing (or for some reason you want the event retransmitted) a NACK must be sent to the ``Tn`` port. Note that the NACK acts as a higher-priority readout request than an event, and is _not_ blocked by ``ALLOW``. However, the current readout must be completed first before the NACK is processed. So if you miss a fragment and send a NACK you shouldn't expect the NACKed fragment before the remaining fragments (or even before another event if multiple are allowed in flight).

A NACK consists of a 64-bit (8 byte) word as described in the TURF-SFC ICD, but the meaning of the 20-bit ``TOTAL`` field is not clear in the ICD. ``TOTAL`` should be set to either ``0xFFFFF``, which re-sends the entire event, or it should be equal to the _offset of the fragment that you want_. In other words, this should be set to the fragment size times the fragment number. (The ICD suggests you can just take the fragment header and send it to Tn - this is incorrect).

## Whole Event Rerequest Example

Suppose that the current event has the 12-bit ``ADDR`` field 24. The 64-bit NACK field should just be ``XXXY_018FFFFF`` where ``XXX`` is do not care and ``Y`` is the current tag value.

This will result in the event being fully retransmitted (starting with fragment 0).

## Fragment Rerequest Example

Again suppose the current event has the 12-bit ``ADDR`` field 24, the fragment size is 1024, and suppose fragment 56 is lost. To retransmit _only_ fragment 56, the 64-bit NACK field should be ``XXXY_0180E000`` because 56*1024 as a 20-bit field is ``0x0E000``.

This will result in the fragment being retransmitted, however its fragment number will be 0 and the length in the fragment header will be equal to the fragment size. This is just because each NACK is just treated as an event readout - a single fragment NACK is just a short event. The ADDR field will be the same. Conceptually, fragment NACKs can be thought of as a ``memcpy`` of fragment size bytes from the low 32 bits (internally there is a constant offset to allow for header expansion but this is transparent to the user). So the above NACK could be considered a ``memcpy`` of 1024 bytes from address ``0x0180E000``.