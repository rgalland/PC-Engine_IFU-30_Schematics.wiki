# Audio Fading Circuit

Figure 1: Audio Mixing and Amplification

![AudioMixingAndAmplification](https://user-images.githubusercontent.com/27197663/201046406-d5612c8d-ea08-4a79-a687-3dfec6d023ea.png)


The ADPCM signal and the CD audio left and right channels can be faded out at 2 different rates via register 180Fh; 2.5s or 6s. In normal operation i.e. when not fading is applied, TR6 (A144) is constantly saturated by pulling the base to GND via R33 and this allows C12 to charge to 5V via R39. When fading is enabled, the IC output (which I expect to be an open collector output) to pull up the base to 5V and thus stop saturation. This will have the effect of discharging C12 through R40 in fast fading mode and through R40 and R41 in slow fading mode. The fading mode is controlling TR7: when the IC pulls the base up, it is saturated which makes it short R41 giving the fast fading mode. When the IC output is floating, the base no longer receives current and the transistor is open giving the slow fading mode.

Figure 2: C12 Charging and Discharging

![C12_ChargingDischarging](https://user-images.githubusercontent.com/27197663/201043936-30e9cd48-fca5-468b-9a99-e7f23113624d.png)

## C12 Charging

The time constant for the charging of C12 is:

$$\tau=R39\times C12=470\times47\times10^{-6}=22.09ms$$ It means that we can consider C12 fully charged after approximately $3\tau$ or 66ms. Therefore, the sound will recover pretty quickly as soon as fading is disabled.

## C12 Discharging

Discharging will happen at 2 different rates based on the state of TR7. TR7 close = fast discharge through R40; TR7 opened = slow discharge through R40 and R41. The time constant for the fast discharging of C12 is:

$$\tau_{1}=R40\times C12=39\times10^{3}\times47\times10^{-6}=1833ms$$ It means that we can consider C12 fully discharged after approximately $3\tau$ or 5499ms. The time constant for the slow discharging of C12 is:

$$\tau_{2}=(R40+R41)\times C12=(39+82)\times10^{3}\times47\times10^{-6}=5687ms$$ It means that we can consider C12 fully discharged after approximately $3\tau$ or 17061ms. We can see that these values are a lot greater than what is mentioned in the CD-ROM BIOS documentation which mentions 2.5s and 6s. This is what what we will explain in the section covering the volume chip, M51131L.

Figure 3: Fast and Slow Discharge Graphs

![R40C12](https://user-images.githubusercontent.com/27197663/201044129-c69a41fe-03ba-427d-aaa9-70fadfe87b4c.png)
![R40R41C12](https://user-images.githubusercontent.com/27197663/201044139-b4b2a56b-af60-4ceb-b2bc-33390c635533.png)


[[https://www.redcrab-software.com/en/Calculator/Electrics/C-Discharge-State|Graphs generated here!]]

## BU4053 - Analogue Switch

Figure 3: Analogue Switch

![AnalogueSwitch](https://user-images.githubusercontent.com/27197663/201044255-cf599e85-d014-4569-9a14-6f909e049645.png)

IC4053 is a 3 channel 2:1 analogue switch. Pin X, Y and Z are the inputs pins for the stereo signals from the CD-ROM and the ADPCM signal. ADPCM already has 3.9V biasing applied, however the CD-ROM signals are coupled with C19 and C20 to remove any biasing that may be present from the CD-ROM but then get biased to 3.9V via R53 and R52. When FADE_SELn connected to pin A, B and C is high, the signals are passed to the rest of the circuitry as is. When FADE_SELn is low, the signals are fed to the volume control IC instead, MM51131L. Note that Inh is tied to GND to always enable it.

## Register 180Fh

This is the register that controls the fading. From looking at the bios, there is only 1 place where this register is written to with value 0Fh. From looking at IC connections and using existing observations from Charles MacDonald, the following conclusion can be made: Main IC P81 is FADE_SELn and is connected to bit1, Main IC P80 is FADE_SPEED and is connected to bit2, Main IC P79 is FADE_EN and is connected to bit3.

Table 1: Register 180Fh
|bit3:FADE_EN|bit2:FADE_SPEED|bit1:FADE_SELn|                 Audio State                 |
|:----------:|:-------------:|:------------:|:-------------------------------------------:|
|     0      |       x       |      x       |                  No fading                  |
|     1      |       0       |      0       |               8 second fading               |
|     1      |       0       |      1       |  No fading (but C12 is discharging slowly)  |
|     1      |       1       |      0       |              2.5 second fading              |
|     1      |       1       |      1       |   No fading (but C12 is discharging fast)   |



## M51131L - Volume Control IC

Figure 5: M51131L Attenuation against Volume Control Voltage

![M51131L_Attenuation](https://user-images.githubusercontent.com/27197663/201044368-49a868fe-2f73-4ddf-a6d0-07f31d2edb0d.png)

With control pin (P12) connected to REF (5.2V), Volume 1 is applied to both left and right channels called simultaneous volume mode in datasheet and Volume 2 is actually used for balance control. In this case, Volume 2 is set to Vref/2 which makes L and R volumes equal. Attenuation is maximum when C12 voltage reaches 0.5V. Based on C12 discharge rates the maximum attenuation will be reached in 4.22s with $\tau_{1}$ and 13.08s with $\tau_{2}$. The CD-BISO documentation mentions 2.5 and 6 seconds but Charles McDonald mentions 2.5s and 8s which are more in-line with the calculations. We can see that if we use the latter values, voltage at C12 reaches 1V with 60dB attenuation from 4.2V (no attenuation) after 2.5s with $\tau_{1}$ and 8s with $\tau_{2}$ which implies that the BIOS documentation is inaccurate.

# ADPCM and CD Audio Amplification

## IC115A&B - Adders

The ADPCM signal and the CD audio channels are fed to dual op-amp IC115 configured as an adder with negative gain. From looking at the resistor values, we can see that that gain will be less than 1 and that ADPCM signal will be amplified a bit less than the CD audio channels.

Figure 6: IC115A&B ADPCM and CD Audio Mixing

![IC115A B](https://user-images.githubusercontent.com/27197663/201045003-ed58d138-fa7d-42c1-bc8b-0fa58016ccd6.png)

At DC level, we will omit the audio signals and only include the biasing voltages.

$$\frac{V_{BIAS}/(R52+R30)+V_{BIAS}/R29+V_{IFU_{R}}/R92}{1/(R52+R30)+1/R29+1/R92}=V_{BIAS}$$

$$\frac{3.9/(15k+22k)+3.9/27k+V_{IFU_{R}}/8.2k}{1/(15k+22k)+1/27k+1/8.2k}=3.9$$

$$3.9/37k+3.9/27k+V_{IFU_{R}}/8.2k=3.9/5.376k$$

$$V_{IFU_{R}}=3.9\times(1/5.376k-1/37k-1/27k)\times8.2k$$

$$V_{IFU_{R}}=3.9V$$

$$V_{IFU_{L}}=3.9V$$ This confirms that biasing will be present on the output. At AC level, we will ignore the biasing voltages to concentrate on the audio signals.

$$\frac{V_{CD_{R}}/R30+V_{ADPCM}/R29+V_{FADE_{R}}/R90+V_{IFU_{R}}/R92}{1/R30+1/R29+1/R90+1/R92}=0$$

$$V_{CD_{R}}/22k+V_{ADPCM}/27k+V_{FADE_{R}}/22k+V_{IFU_{R}}/8.2k=0$$

$$V_{IFU_{R}}=-8.2k\times(V_{CD_{R}}/22k+V_{ADPCM}/27k+V_{FADE_{R}}/22k)$$ $$V_{IFU_{R}}=-\left(V_{CD_{R}}\times8.2/22+V_{ADPCM}\times8.2/27+V_{FADE_{R}}\times8.2/22\right)$$ $$V_{IFU_{L}}=-\left(V_{CD_{L}}\times8.2/22+V_{ADPCM}\times8.2/27+V_{FADE_{L}}\times8.2/22\right)$$ When not in fading mode, gain is 8.2/22 = 0.373 for CD audio channels and 8.2/27 = 0.304 for ADPCM signal. When fading is enabled, CD audio channels are connected directly to the M51131L inputs however ADPCM goes through a 47k resistor. I would expect this is due to the 150kohm resistance on the M51131L inputs and therefore adding the 47k resistor in series maintains the 22/27 ratio applied in normal mode between CD and ADPCM as 150/(47+150) is close to 22/27.

## IC117A - Adder

Figure 7: IC117A Configured as Adder

![IC117A](https://user-images.githubusercontent.com/27197663/201044793-da76ff19-da16-4f80-9fd2-1b5a88f91a48.png)

This opamp mixes the IFU signals (CD and ADPCM) to send then back as mono to the PC-Engine to be present on the RF connector (which is always mono). At DC level, we will omit the audio signals and only include the biasing voltages.

$$\frac{V_{IFUL}/R16+V_{IFUR}/R22+V_{IFULR}/R21}{1/R16+1/R22+1/R21}=V_{BIAS}$$ $$\frac{3.9/33k+3.9/33k+V_{IFULR}/39k}{1/33k+1/33k+1/39k}=3.9$$ $$V_{IFULR}=39k\times3.9\times(1/11.595k-1/33K-1/33K)$$ $$V_{IFULR}=3.9V$$ At AC level, we will ignore the biasing voltages to concentrate on the audio signals.

$$\frac{V_{IFUL}/R16+V_{IFUR}/R22+V_{IFULR}/R21}{1/R16+1/R22+1/R21}=0$$ $$V_{IFUL}/33k+V_{IFUR}/33k+V_{IFULR}/39k=0$$ $$V_{IFULR}=-V_{IFUR}\times39/33-V_{IFUR}\times39/33$$ Gain is 39/33 = 1.18 and signal is inverted which effectively cancels out the inversion from the previous stage.

## PCE Audio Signals

Figure 8: PCE Audio Signals

![PCE_Audio](https://user-images.githubusercontent.com/27197663/201044881-2c9e64f6-4e1d-4db7-9556-4f05dc5c202e.png)

PC-Engine console left and right audio signals are fed to the IFU PCB in order to be mixed with the CD and ADPCM signals. When the console is not inserted or not powered, TR21 and TR22 are saturated taking these signals to ground probably to stop picking up noise. C56 and C57 are coupling capacitors removing any DC. Each channel has a passive low-pass filter with $f_{C}=1/2\pi RC=1/\left(2\pi\times1k\times15\times10^{-9}\right)=10612Hz$.

## IC116A&B - Adders

Figure 9: IC116A&B Adders

![IC116A B](https://user-images.githubusercontent.com/27197663/201044939-47fa9586-0874-4e0c-8f9b-d29410c6d244.png)

The purpose of these opamps are to mix the PCE audio signals with the IFU audio signals. IC116A&B are configured as an adder with negative gain. From looking at the resistor values, we can see that that gain will be greater than 1 in such way that it will recover the CD audio amplitude. ADCPM amplitude will be slightly less because of the previous stage. At DC level, we will omit the audio signals and only include the biasing voltages.

$$\frac{V_{IFUL}/R32+V_{BIAS}/(R118+R31)+V_{AUDIOL}/R93}{1/R32+1/(R118+R31)+1/R93}=V_{BIAS}$$ $$3.9/22k+3.9/(15k+22k)+V_{AUDIOL}/62k=3.9\times(1/22k+1/(15k+22k)+1/62)$$ $$V_{AUDIOL}=62k\times3.9\times(1/11.285k-1/22K-1/37K)$$ $$V_{IFULR}=3.9V$$ At AC level, we will ignore the biasing voltages to concentrate on the audio signals.

$$\frac{V_{IFUL}/R32+V_{PCEL}/R31+V_{AUDIOL}/R93}{1/R32+1/R31+1/R93}=0$$

$$V_{IFUL}/R32+V_{PCEL}/R31+V_{AUDIOL}/R93=0$$

$$V_{AUDIOL}=-R93\times(V_{IFUL}/R32+V_{PCEL}/R31)$$

$$V_{AUDIOL}=-V_{IFUL}\times62/22-V_{PCEL}\times62/22$$ Gain is 62/22 = 2.818. Multiplied by previous gain, we get $8.2/22\times62/22=1.05$ close enough to 1 (by 5%). Before the signals leave the board, TR4 and TR3 can kill the signals when AUDIO_ENn is high. This can come from various sources like 5V not present, PC-Engine not plugged in or main IC disabling audio. No documentation explains how the latter could be achieved.