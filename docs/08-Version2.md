# Version 2.0

## Overview

The first version of the Automated Laundry Folding Device provided valuable experience in mechanical design, embedded systems development, PCB manufacturing, and communication between individual subsystems.

Although the original design consisted of four individual subsystems, technical difficulties limited the final integration to two functional PCBs. These two subsystems successfully demonstrated sensor detection, UART communication, and coordinated responses between microcontrollers. However, the complete automated folding sequence could not be demonstrated or verified.

Version 2.0 would focus on simplifying the overall design, improving hardware and software reliability, completing subsystem integration, and developing a fully functional automated folding device that satisfies the original product requirements.

## Mechanical Improvements

### Simplification of the Folding Mechanism

The mechanical design could be further refined to reduce unnecessary complexity while maintaining the required folding functionality. The dimensions and movement of the folding panels should be evaluated to ensure that garments can be folded consistently without interfering with adjacent panels.

### Improved Motor and Actuator Mounting

Dedicated mounting structures for the DC motors and linear actuator could improve mechanical stability and alignment. These mounting structures should provide sufficient support during operation while allowing components to be easily accessed, adjusted, or replaced during maintenance.

### Improved Structural Durability

The structural materials, panel thicknesses, hinges, and mechanical connections should be evaluated to improve durability and reduce unwanted movement during repeated folding cycles. The overall structure should remain sufficiently rigid without introducing unnecessary weight or increasing manufacturing complexity.

## Electrical Improvements

### Simplification of Individual Subsystems

Version 2.0 would involve reevaluating the electrical components assigned to each subsystem. Unnecessary components should be eliminated wherever possible while ensuring that each subsystem continues to satisfy the product requirements. This would reduce circuit complexity, simplify PCB assembly, and improve overall system reliability.

### Improved PCB Designs

Each individual PCB should undergo a more thorough design verification process before manufacturing. Component footprints, electrical connections, microcontroller pin assignments, connector locations, and mounting requirements should be carefully reviewed.

Additional attention should be given to component placement and descriptive silkscreen labeling to simplify assembly, troubleshooting, and subsystem integration.

### Improved Power Distribution and Wiring

A more organized power distribution system could simplify electrical connections between individual subsystems. The voltage and current requirements of each subsystem should be evaluated to ensure that the selected power supplies, voltage regulators, and protection components are appropriate.

Standardized connectors with secure mechanical connections could also reduce the possibility of loose connections, incorrect wiring, and accidental disconnections during operation.

### Improved Garment Detection

The existing photoresistor-based garment detection system could be improved by investigating alternative sensing methods, such as active infrared sensors and pressure-actuated switches.

Combining multiple sensing methods could improve garment detection reliability and reduce sensitivity to changes in ambient lighting. However, these sensors would require additional testing to ensure that lightweight garments can be detected consistently.

### Improved Motor Driver Integration

The motor drivers should be evaluated based on the actual operating and stall current requirements of the motors. Additional testing should be performed to ensure that the motors and actuators can operate reliably under the mechanical loads associated with folding garments.

## Software Improvements

### Standardized Communication Between Subsystems

Although UART communication was successfully demonstrated between two individual PCBs, Version 2.0 would require a standardized communication protocol across all four subsystems.

The team should establish a clearly documented message structure identifying which subsystem transmits each command, which subsystem receives it, and what action should occur in response. Acknowledgment messages could also be introduced to confirm that commands have been successfully received and processed.

### Improved Folding Sequence

The complete folding operation could be implemented using a state-machine-based software architecture. Each stage of the folding process would represent a defined system state, with transitions occurring only after the necessary conditions have been satisfied.

This approach would provide better coordination between individual subsystems and reduce the possibility of folding panels operating in an incorrect sequence.

### Improved Sensor Processing

Sensor readings could be improved through calibration, filtering, and more reliable detection thresholds. Rather than responding immediately to a single sensor reading, the software could evaluate multiple consecutive readings before confirming garment presence.

This would reduce the possibility of unintended activation caused by temporary changes in sensor readings.

### Improved Error Handling and System Reliability

Version 2.0 could incorporate additional error-handling mechanisms, including communication timeouts, invalid message detection, actuator movement timeouts, and fault indicators.

If a subsystem fails to respond or an unexpected condition is detected, the software should prevent the folding sequence from continuing until the issue has been resolved.

### Improved Subsystem Testing

Individual software functions and communication interfaces should be tested incrementally throughout development. Each subsystem should be independently verified before being integrated with the remaining subsystems.

A standardized testing procedure would help identify hardware and software incompatibilities earlier and improve the likelihood of successful full-system integration.

## Safety and User Experience

### Improved Safety Mechanisms

Since the device contains moving folding panels, motors, and a linear actuator, additional safety considerations should be incorporated into Version 2.0.

A dedicated emergency stop mechanism should be implemented to disable actuator power when necessary. Mechanical guards and appropriate movement limits should also be considered to reduce the risk of users coming into contact with moving components or pinch points.

The effectiveness of these safety mechanisms would need to be verified through appropriate testing.

### Improved User Interface

The user interface could be improved through clearly labeled start and stop buttons and additional status indicators. Different LED indicators could communicate whether the device is ready, currently operating, has completed a folding cycle, or has encountered a technical issue.

These improvements would make the device easier to operate and provide users with clearer information regarding its current operating condition.

### Improved Overall Functionality

Version 2.0 should prioritize completing and verifying a consistent automated folding cycle before introducing additional features. Once the fundamental folding operation has been successfully implemented, further improvements could include adjustable folding parameters and support for different garment sizes.

## Conclusion

Version 2.0 of the Automated Laundry Folding Device would build upon the experience gained during the initial development process while addressing the technical limitations that prevented complete system integration.

By simplifying the mechanical and electrical designs, improving PCB verification, standardizing subsystem communication, refining the folding sequence, and incorporating additional safety mechanisms, the next version could provide a more reliable and user-friendly automated folding device.

The primary objective of Version 2.0 would be to achieve complete integration of all four subsystems and successfully demonstrate a repeatable automated garment-folding cycle that satisfies the original product requirements.

