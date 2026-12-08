
# Reflection

## Lessons Learned

Throughout the development of the Automated Laundry Folding Device, our team gained valuable experience in embedded systems design, collaborative decision-making, hardware and software development, subsystem integration, and project management. The following are the ten most important lessons we learned throughout the project.

### 1. Developing a Clear and Functional Block Diagram

One of the most important lessons we learned was understanding the purpose of a block diagram beyond simply representing the components of a system. During our design review, we received feedback regarding the clarity of our subsystem connections and communication protocols. A well-developed block diagram should clearly identify which subsystem transmits information, which subsystem receives it, what information is being exchanged, and the direction of communication. Establishing these details early would have provided a clearer foundation for individual subsystem development and final system integration.

### 2. Avoiding Unnecessary Design Complexity

During the initial design stages, our team occasionally overengineered certain aspects of the system by considering additional components and functionalities that were not necessarily required to meet the product requirements. This increased the complexity of individual subsystems and created additional responsibilities for team members. We learned that a simpler design that effectively satisfies the project requirements is often more practical than a complicated design with unnecessary features. Design decisions should prioritize functionality, feasibility, reliability, and the available development time.

### 3. Collaborative Component Selection and Distribution of Responsibilities

Our team experienced difficulties when shortlisting the components required for the final system. We learned that component selection should involve more collective discussion rather than being treated entirely as an individual responsibility. Team members should evaluate whether each component is necessary, compatible with other subsystems, and appropriate for the intended functionality. Better communication during component selection would also help distribute responsibilities more evenly, prevent unnecessary workloads, and ensure that each subsystem satisfies the project requirements without introducing excessive complexity.

### 4. Starting Development Earlier and Planning for Unexpected Delays

We learned that the time available for project development can become significantly shorter than originally anticipated due to unexpected circumstances. PCB manufacturing delays, design revisions, nonfunctional components, software issues, and unexpected loss of project files can all reduce the time available for final assembly and integration. Beginning development earlier and establishing internal deadlines ahead of official submission dates would provide additional time to address these challenges. Future project schedules should include sufficient contingency time rather than assuming that every development stage will proceed as planned. Maintaining regular backups of important design and software files is also essential to prevent unnecessary setbacks.

### 5. Thoroughly Reviewing PCB Designs Before Manufacturing

PCB manufacturing represents a critical stage of the project because there are limited opportunities to correct physical design errors after the boards have been ordered. Since our manufacturing opportunity was limited to a single PCB order, design mistakes could significantly affect the remaining development process. We learned that every team member should thoroughly review their electrical schematic, PCB layout, component footprints, pin assignments, electrical connections, and assembly requirements before submitting manufacturing files. Component placement and accessibility should also be considered to simplify the soldering and assembly process. Conducting additional peer reviews within the team could help identify errors that an individual designer might overlook.

### 6. Establishing a Clear System Operation Roadmap

In addition to developing a detailed block diagram, we learned the importance of establishing a clear, step-by-step roadmap describing how the complete system should operate. The team should collectively determine which operation occurs first, which subsystem initiates the next operation, what conditions must be satisfied, and how each subsystem responds to incoming information. This includes defining what messages are transmitted, when they are transmitted, and which subsystem is responsible for receiving and processing them. Establishing this operational sequence before individual software development would reduce uncertainty and ensure that all team members are working toward the same system behavior.

### 7. Seeking Feedback Beyond Scheduled Design Reviews

We learned that communication with instructors and teaching assistants should occur consistently throughout the development process rather than being limited to scheduled design reviews. Seeking feedback earlier could help identify unnecessary design complexity, incorrect assumptions, and potential hardware or software issues before significant time is invested in a particular approach. Regularly discussing design decisions and technical difficulties with instructors and teaching assistants would allow the team to make more informed decisions and reduce the likelihood of major revisions later in the semester. Taking advantage of office hours and available laboratory assistance can be particularly beneficial when encountering unfamiliar technical challenges.

### 8. Developing Proficiency in KiCad

Throughout the project, our team learned the importance of becoming familiar with KiCad early in the semester. Initially, creating electrical schematics, assigning component footprints, routing PCB traces, and navigating the software required a considerable amount of time. However, as we became more comfortable with the software and its features, the hardware design process became significantly easier and more efficient. Developing proficiency in KiCad earlier would have allowed us to complete our schematics and PCB layouts more quickly, leaving additional time for design verification, manufacturing, and assembly. We learned that investing time in understanding engineering software early can save a significant amount of development time later in the project.

### 9. Testing and Integrating Subsystems Earlier

Our experience demonstrated the importance of testing individual subsystems and their communication interfaces well before the final demonstration. Although each subsystem has its own hardware and software responsibilities, its functionality must ultimately be compatible with the rest of the system. Due to technical difficulties, our team was only able to integrate two of the four individual PCBs for the final demonstration. Although these two boards successfully demonstrated sensor detection and inter-subsystem communication, the complete automated folding sequence could not be verified. Performing incremental integration tests throughout the semester would help identify communication problems, hardware incompatibilities, and software errors earlier, reducing the number of unresolved technical issues during the final integration stage.

### 10. Understanding MPLAB X IDE and Microcontroller Configuration

Another important lesson was developing a thorough understanding of MPLAB X IDE and MPLAB Code Configurator (MCC). Writing functional embedded C code is only one part of developing a working embedded system. Correctly assigning microcontroller pins, configuring peripheral settings, selecting appropriate input and output modes, and establishing consistent UART communication settings are equally important. Incorrect configurations can introduce technical difficulties even when the electrical hardware and software logic are otherwise correct. We learned that verifying the microcontroller configuration against the electrical schematic and understanding the purpose of each peripheral setting can significantly reduce troubleshooting time and improve subsystem integration. Becoming familiar with these software tools earlier would also allow team members to spend more time developing and testing their intended system functionality.

## Recommendations for Future Students

Based on our team's experience throughout EGR304, we would provide the following five recommendations to future students preparing to take this course.

1. **Become familiar with KiCad before taking the course.** Practice creating electrical schematics, assigning component footprints, routing PCB traces, and performing electrical and design rule checks. Becoming comfortable with the software early will significantly improve hardware development efficiency and provide more time for design verification and assembly.

2. **Develop a strong understanding of MPLAB X IDE and MCC.** Learn how to assign microcontroller pins, configure GPIO, ADC, PWM, UART, and clock settings, and understand how peripheral configurations interact with embedded C code. Students should also practice programming and testing individual microcontroller peripherals before beginning their project.

3. **Establish a clear and practical system architecture early.** Develop a detailed block diagram, define communication protocols, establish a step-by-step operational sequence, and collectively select only the components necessary to satisfy the product requirements. Teams should prioritize simplicity and functionality while distributing responsibilities fairly among team members.

4. **Start development early and thoroughly verify PCB designs before manufacturing.** Allow sufficient time for unexpected technical difficulties, manufacturing delays, design revisions, assembly, and integration. Maintain backups of important project files and carefully review all PCB manufacturing files before placing an order, as opportunities to correct physical design errors may be limited.

5. **Communicate regularly with teammates, instructors, and teaching assistants.** Seek feedback outside scheduled design reviews, discuss technical difficulties as they arise, monitor individual subsystem progress, and conduct integration testing as early as possible. Consistent communication can prevent minor technical difficulties from developing into major obstacles that affect the entire team's progress.
