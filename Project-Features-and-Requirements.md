# Mobile Application: 
Traceability links: <sup>[1](https://github.com/DIT112-V20/group-02/pull/25)</sup>, <sup>[2](https://github.com/DIT112-V20/group-02/pull/34)</sup>, <sup>[3](https://github.com/DIT112-V20/group-02/pull/39)</sup>, <sup>[4](https://github.com/DIT112-V20/group-02/pull/47)</sup>, <sup>[5](https://github.com/DIT112-V20/group-02/pull/49)</sup>, <sup>[6](https://github.com/DIT112-V20/group-02/pull/51)</sup>, <sup>[7](https://github.com/DIT112-V20/group-02/pull/52)</sup>, <sup>[8](https://github.com/DIT112-V20/group-02/pull/53)</sup>

We wanted a feature that allowed the user to control the car without needing to have it plugged into a computer to receive inputs. By developing an accompanying mobile app we will be able to control the car remotely via Bluetooth. The goal for this feature is to allow the user of the app full control of the car as well as the ability to switch between manual and automatic driving modes.
***

## Functional requirements: 
1. The app shall connect to the car. 
1. The app shall be used to command the car.
1. The app shall be able to send and receive commands from the car.
1. The app shall interpret information from the car into user-friendly feedback.
1. The app shall have a "help" section.

## Non-functional requirements: <sup>[]()</sup>
1. The app shall secure user information and not risk potential information breaches.
1. The app shall be easy to setup and start using.
1. The app shall send and receive information to the car using Bluetooth.
1. The app shall be easy to understand for hard of sight users.
1. The app shall provide physical, auditory, and/or visual feedback when receiving information from the car.
1. The app shall be simple to navigate.

# SmartCar:
## Regarding Bluetooth
Traceability links: <sup>[1](https://github.com/DIT112-V20/group-02/pull/8)</sup>, <sup>[2](https://github.com/DIT112-V20/group-02/pull/16)</sup>, <sup>[3](https://github.com/DIT112-V20/group-02/pull/25/files)</sup>, <sup>[4](https://github.com/DIT112-V20/group-02/pull/7/files)</sup>, <sup>[4](https://github.com/DIT112-V20/group-02/pull/53/files)</sup>

In order to have a reliable communication method that could work wherever the user and car are, we need to implement Bluetooth connectivity. Through this we need to be able to send and receive commands to and from the car and handle them accordingly. The commands sent to the car should be responsive and likewise the commands received from the car should be translated into an understandable message for the user.
***

### Functional requirements:
1. The car shall connect to a device via Bluetooth.
1. The car shall send and receive commands via Bluetooth.

### Non-functional requirements:
1. The car shall be able to connect to any device compatible with the application and Bluetooth.
1. The car shall be able to travel at least 5 meters ahead of the user while maintaining a Bluetooth connection.
1. The car shall send information to the app depending on its current state.
1. The car shall respond quickly and accordingly when receiving a command.

## Regarding obstacle avoidance
Traceability links: <sup>[1](https://github.com/DIT112-V20/group-02/pull/6)</sup>, <sup>[2](https://github.com/DIT112-V20/group-02/pull/20)</sup>, <sup>[3](https://github.com/DIT112-V20/group-02/pull/30)</sup>, <sup>[4](https://github.com/DIT112-V20/group-02/pull/40)</sup>, <sup>[5](https://github.com/DIT112-V20/group-02/pull/50)</sup>

Since the car will have self-driving capabilities it should have a feature to detect approaching obstacles and navigate them appropriately. This feature will guide the car around obstacles as well as the user via audio messages from the [mobile app](https://github.com/DIT112-V20/group-02/wiki/Project-Features-and-Requirements#mobile-application). The car should be able to measure the distance between itself and obstacles in front and to the sides and navigate accordingly.
***

### Functional requirements:
1. The car shall detect obstacles.
1. The car shall navigate around obstacles.
1. The car shall maintain a distance from obstacles.

### Non-functional requirements:
1. The car shall stop at least three centimeters (3cm) from upcoming obstacles.
1. The car shall notify the user via the app in a timely manner.
1. The car shall navigate obstacles in a non-random fashion.

## Regarding SmartCar movement
Traceability links: <sup>[1](https://github.com/DIT112-V20/group-02/pull/7)</sup>, <sup>[2](https://github.com/DIT112-V20/group-02/pull/25)</sup>, <sup>[3](https://github.com/DIT112-V20/group-02/pull/30)</sup>

The car should be able to be controlled fully by the user but also able to control itself. Even while in manual mode the car checks its distance to nearby obstacles so that it does not drive into anything. It should be responsive when receiving commands via the mobile app.
***

### Functional requirements:
1. The car shall be driven manually or automatically.
1. The car shall be able to switch between manual and automatic driving.
1. Both driving modes shall use [obstacle avoidance](https://github.com/DIT112-V20/group-02/wiki/Project-Requirements#regarding-obstacle-avoidance).

### Non-functional requirements:
1. The car shall be able to move in any direction.
1. The car shall be able to vary in speeds.
1. The car shall be able to switch between manual and automatic driving at the push of a button.
1. The car shall behave in a predictable manner.