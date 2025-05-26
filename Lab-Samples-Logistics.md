# Lab Samples Logistics

Briefly speaking, in this mission the robot should transport lab samples from the patients room to the laboratory. You can see the full description as follows:

> Lab samples should be transported from patient floors to the laboratory. A nurse responsible for collecting a sample can request a delivery to the laboratory. Each sample before collection is identified with a barcode. The nurse inserts data about the sample in a track system. Samples are transported in secure locked drawers. In the laboratory, the sample can be picked by a robotic arm or laboratory personnel. Only authorized personnel or specific robots in specific locations should be able to open the locked drawers. The robotic arm picks up samples, scans the barcode in each sample, sorts, and loads the samples into the entry-module of the analysis machines. Information about where and when a given sample was picked should be logged securely. The time between sample collection and laboratory delivery should be tracked to be sure that it goes according to laboratory protocols.

## BT

The following nodes are used for implementing this mission

### approach_person

![approach_person](https://github.com/user-attachments/assets/b664d040-815d-4781-8380-6abd10b8d452)

In this node, the id of the person to be approached is published to the topic `approach_person`. The id will be stored in the blackboard as `person_id`.

The id can be published in a separate terminal as follows:

```
ros2 topic pub /approach_person std_msgs/msg/String "data: '12345'"
```

### navTo

![navTo](https://github.com/user-attachments/assets/9cffef30-c2f7-4d59-92fb-e612d9bb6214)

The navTo node is to set the coordinates of a specific point in the map for the robot to navigate to

### authenticate_person

![image](https://github.com/user-attachments/assets/4556742f-7b58-49b2-ac70-175c24907ead)

This node will read the specified port from the blackboard and check it against the authorized people in the database. The id of the authenticated person will be publish by the specified number of times to the topic `authenticated_person`.

### open_drawer and wait_for_deposit

![open_drawer](https://github.com/user-attachments/assets/c488645c-bf7d-4c7e-9191-46d0371f77f1)

Both nodes work in collaboration to manipulate the drawers of the robot. At the execution of the `open_drawer` node, a signal must be published. After the signal is received, the drawers will keep open until a new signal to tell the robot that the sample is loaded/unloaded is received or the waiting time is finished.

### approach_arm

![image](https://github.com/user-attachments/assets/01dee3bf-a2f9-49f9-a883-59c9e092cfcd)

This node acts like the `approach_person` node, but now the topic to publish the arm id is `approach_arm`.

### send_ready_signal

![image](https://github.com/user-attachments/assets/18e7bf3b-0698-4cb0-9192-7cfe9cbe5b2e)

This node publishes a message when the robot has arrived to the location of the robotic arm and is ready to load/unload the samples.

### request_human_assistance

![image](https://github.com/user-attachments/assets/dcbbbcce-1edf-4c88-8d22-0cfe9a494ca2)

This fallback node will try to request for human assistance, in case the robotic arm has failed to load/unload the samples.

## The big picture 

![image](https://github.com/user-attachments/assets/f8656cb4-9053-48c8-85e5-b34a6e12789c)

