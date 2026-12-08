
# Resources

This section documents the final hardware development, subsystem integration, and functional demonstration of Team 209's Automated Laundry Folding Device.

## Final Hardware System

![Final System](TeamPictureEGR304.jpg)

**Figure 1:** Final hardware setup during subsystem integration.

The image above shows two of the four individual PCBs designed for the automated laundry folding device, including PIC18F57Q43 Curiosity Nano microcontrollers, a DC motor, sensor circuitry, and electrical connections between the individual subsystems.

The assembled hardware represents the team's progress in PCB design, manufacturing, component assembly, embedded software development, and subsystem communication.

## Subsystem Communication and Functional Demonstration

![Subsystem Communication Demonstration](PCBTeamWorking.png)

**Figure 2:** Functional demonstration of communication between the two integrated subsystem boards.

The image above demonstrates communication between the two functional PCBs. During testing, the photoresistor on one subsystem was manually covered to simulate garment presence by reducing the amount of light reaching the sensor.

The microcontroller detected the change in light intensity and transmitted a signal to the other subsystem through UART communication. The illuminated LED on the receiving board provided a visual indication that the transmitted signal was successfully received and interpreted.

This demonstration was performed to verify sensor detection, inter-subsystem communication, and the ability of one microcontroller to trigger a response on another microcontroller.

## Final Integration and Technical Limitations

The original system design consisted of four individual subsystems intended to work together to perform the complete automated garment-folding sequence.

However, due to technical difficulties and the incomplete functionality of the remaining two PCBs, only two of the four individual subsystems could be successfully integrated for the final demonstration.

As a result, the complete automated folding sequence and full system functionality could not be demonstrated.

Instead, the team utilized the two functional PCBs to demonstrate the fundamental operating principles of the proposed system, including sensor-based detection, UART communication, and coordinated responses between individual microcontrollers.
and provided evidence of functional communication between the completed subsystems and established a foundation for future development and integration of the remaining hardware.

