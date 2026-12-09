# Source-Measurement-Unit
Fully custom source measurement unit with interfacing to PC through ethernet and usb. Make it possible to see output on phone. 5 V USB mode, potentialy adding wall power later. Capeable of forcing voltage and measuring current, or forcing current and measuring voltage. Can both source and sink power, 



How Active Load Testers Control Current (from AI)

• Closed-Loop Feedback Control. The tester uses a high-speed feedback loop to lock the current at your chosen target, even if the input voltage fluctuates.
• The Sense Resistor (Shunt). Incoming current passes through a known, ultra-low-resistance precision shunt resistor. By measuring the tiny voltage drop across this resistor, the tester calculates the exact real-time current using Ohm's Law (I = V / R).
• The Error Amplifier (Op-Amp). An operational amplifier compares the measured current signal against a reference voltage representing your target current setting.
• The Power Transistor (MOSFET/BJT). If the actual current is too low, the op-amp increases the drive signal to a power MOSFET, lowering its internal resistance to let more current flow. If the current is too high, it reduces the drive signal, increasing resistance to choke the flow back down.
• Heat Dissipation. Because the tester is intentionally dropping a set voltage while pulling a set current, it converts that electrical energy (P = V × I) directly into heat, which is absorbed by large aluminum heatsinks and cooling fans.
