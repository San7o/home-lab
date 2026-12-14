Radio Wave Fundamentals
=======================

Wireless communication standards like WiFi uses radio waves to transmit
information. A radio wave is a type of electromagnetic signal that can carry
information through the air over relatively long distances. Sometimes readio
waves are referred to as radio frequency (RF) signals.

Radio waves can be characterized by amplitude, frequency and phase.

* The *amplitude* of a radio wave indicates its strength, and is measured in
  Watts (the unit of power) or in dBm units (decibels references to 1 mW). You
  can convert between one measure and the other with the following formula:

.. math:: dBm = 10 \log_{10}(mW)
.. math:: mW = 10^{(dBm / 10)}

* The *frequency* of a radio wave is the number of times per second that the
  signal repeats itself, and is measured in Hertz (Hz) which is the number of
  cycles occurring each second. 802.11 WLANs use radio waves having frequencies
  of 2.4 GHz and 5 GHz. Theoretically, higher-frequency signals propagate over a
  shorter range than lower-frequency signals. In practice, this may not be
  always the case.

* The *phase* of a radio wave corresponds to how far the signal is offset from a
  reference point. By convention, each cycle of the signal spans 360 degrees, so
  phase is measured in degrees.

RF System Components
--------------------

RF systems are composed of receivers and transmitters. Both parties have a
transceiver and an antenna; the transmission medium is primarily air, but there
might be obstacles such as walls and furniture.

RF Transceiver
~~~~~~~~~~~~~~

The RF *transceiver* consists of a transmitter and a receiver. The transmitter
transmits the radio wave on one end of the system, and the receiver receives the
radio wave on the other side of the system.

A transmitter first *modulates* electrical digital signals that represent
information (data bits, 1s and 0s) into radio waves at the desired frequency,
which are amplified by an *amplifier* and propagated in the space via an
antenna.

At the destination, a receiver detects the relatively weak RF signal, amplifies
it, and demodulates it into data types applicable to the destination computer.
The radio wave at the receiver must have amplitude that is above the receiver
sensitivity of the receiver, or he will not be able to decode it. The minimum
receiver sensitivity depends on the data rate.

RF Modulation
~~~~~~~~~~~~~

RF modulation transforms digital data, such as binary 1s and 0s, from the
network into an RF signal suitable for transmission through the air. This
involves converting the digital signal representing the data into an analog
signal. To represent the data, the modulation signal varies the carrier signal
in a manner that represents the data. This can be done in different ways.

* *Amplitude-Shift Keying* (ASK): use amplitude modulation of the signal to
  represent the data. This does not work very well with RF systems because there
  are signals (noise) present inside buildings and outdoors that alter the
  amplitude of the radio wave, which causes the receiver to demodulate the
  signal incorrectly.

* *Frequency-Shift Keying* (FSK): use changes to the frequency of the carrier
  signal to represent data. The receiver can detect this shift in frequency and
  demodulate the results as a 0 data bit. As a result, FSK avoids the impacts of
  common noise that exhibits shifts in amplitude.

* *Phase-Shift Kaying* (PSK): use signal phase to represent data, while the
  frequency remains constant. The data can correspond to a specific positive or
  negative amount relative to a reference. As with FSK, PSK is mostly immune to
  common noise that is based on shifts in amplitude.

* *Quadrature Amplitude Modulation* (QAM): use both the amplitude and phase of
  the carrier to represent patterns of data, often referred to as symbol. THe
  advantage of QAM is the capability of representing large groups of bits as a
  single amplitude and phase combination. In fact, some QAM-based systems make
  use of 64 different phase and amplitude combinations, resulting in the
  representation of 6 data bits per symbol.

Spread Spectrum
~~~~~~~~~~~~~~~

After modulating the digital signal into an analog carrier signal using FSK, PSK
or QAM, some WLAN transceivers spread the modulated carrier over a wider
spectrum to comply with regulatory rules. This process, called *spread
spectrum*, significantly reduces the possibility of outward and inward
interference. This was developed originally for the military, to prevent Nazis
from listening to radio communication.

Spread spectrum radio components use either direct sequence of frequency hopping
for spreading the signal.

* *Direct sequence* modulates a radio carrier by a digital code with a bit rage
  much higher than the information signal bandwidth. For example, the code
  `00010011100` may represent just the bit `1`. This increase in the number of
  bits sent to represent the data effectively spreads the signal across a wider
  portion of the frequency spectrum.

* *Frequency hopping* changes the radio carrier from one frequency to another
  within a specific range. The sequence of changes should look random, but the
  receiver must know which frequency to listen to at a particular time.

Orthogonal Frequency-Division Multiplexing
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Instead of using spread spectrum, higher-speed WLANs make use of orthogonal
frequency-division multiplexing (OFDM). OFDM divides a signal modulated with
FSK, PSK, or QAM across multiple sub-carriers occupying a specific channel.
Multiple sub-channels provide parallel transmission. This is extremely
efficient, and has been used since ADSL for telephony.

RF Signal Propagation
---------------------

A radio wave propagates fairly freely through the air and with some resistance
through obstacles, such as walls and furniture.

Attenuation
~~~~~~~~~~~

As a radio signal propagates through the transmission medium, it experiences a
decrease in amplitude (signal loss) referred to as *attenuation*.

A large part of the decrease in amplitude with attenuation results from what is
known as *free space loss* (FSL). The atmosphere causes the modulated signal to
attenuate exponentially as the signal propagates farther away from the antenna.
Therefore, the signal must have enough power to reach the desired distance at an
acceptable signal level that the receiver needs for decoding purposes. The
amplitude of a radio wave is proportional to the inverse of the square of the
distance from the source. You can calculate the attenuation (in dB) of a radio
signal in free space (line of sight with no obstructions) by using the following
formula:

.. math:: FSL(dB) = 20 \log_{10} (d) + 20 \log_{10} (f) - 147.56

where :math:`d` is the distance from the transmitter in meters, and :math:`f` is
the frequency in Hertz. Keep in mind that this calculation is for completely
open space, and other factors such as the shape of the room and obstacles might
make the attenuation more or less. Also, fog, snow and smog increase the amount
of water in the air and can cause significant attenuation.

Multipath Propagation
~~~~~~~~~~~~~~~~~~~~~

Multipath propagation occurs when portions of a radio wave take different paths
when propagating from source to destination: a portion of the signal might go
directly to the destination, and another part might bounce from a desk to the
ceiling and the destination. As a result, some of the signal will encounter
delay and travel longer paths to the receiver.

Noise and Signal-to-Noise Ratio
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The capability of a receiver to make sense of the radio waves it receives
depends on the presence of other nearby radio waves, referred to as interfering
signals, or noise. This noise can distort the communications, making it
difficult for the receiver to correctly understand the data being sent.

In general, an average noise of `-95` dBm (often referred to as *noise floor*)
exists because of the electromagnetic impacts of the atmosphere. In addtion to
the noise floor, other electromagnetic devices, such as microwave ovens,
cordless phones, and other wireless networks, may operate sporadically and
increase the average noise level to `-90` dBm and even `-80` dBm in some areas.

An important signal measurement is the signal-to-noise (SNR) ration, which
provides a figure of merit for a particular radio wave. The SNR (in dB) at a
particular point in a network is simply the signal power (in dBm) of the radio
wave minus the noise power (in dBm) at that point. For 802.11 wireless networks,
it is important to ensure that the SNR at the receiver is at least 15 to 20 dB
(maybe higher for some applications) to provide a safety margin to ensure that
noise fluctuations do not cause too many retransmissions.
