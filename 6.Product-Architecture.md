#Product Architecture

<img width="866" height="527" alt="image" src="https://github.com/user-attachments/assets/34610236-7e55-47d7-95fe-2a7998db3302" />


## Activity 2.2 : Subsystem List

| SL. No | Subsystem          |
|--------|--------------------|
| 1      | Control System     |
| 2      | Processing system  |
| 3      | Power System       |
| 2      | Motion System      |
| 3      | Support System     |


### Control System

| Type     | Processing System | Power System | Motion System | Support System |
|----------|------------------|--------------|---------------|----------------|
| Spatial  | Yes              | No           | No            | No             |
| Data     | Yes              | No           | Yes           | No             |
| Material | No               | No           | No            | No             |


### Processing System

| Type     | Control System | Power System | Motion System | Support System |
|----------|---------------|--------------|---------------|----------------|
| Spatial  | Yes           | Yes          | Yes           | Yes            |
| Data     | Yes           | No           | Yes           | Yes            |
| Material | No            | No           | No            | No             |


### Power System

| Type     | Control System | Processing System | Motion System | Support System |
|----------|---------------|-------------------|---------------|----------------|
| Spatial  | No            | Yes               | Yes           | Yes            |
| Data     | No            | No                | No            | No             |
| Material | No            | No                | No            | No             |

### Motion System

| Type     | Control System | Processing System | Power System | Support System |
|----------|---------------|-------------------|--------------|----------------|
| Spatial  | Yes           | Yes               | Yes          | Yes            |
| Data     | Yes           | Yes               | No           | No             |
| Material | No            | No                | No           | No             |


### Support System

| Type     | Control System | Processing System | Power System | Motion System |
|----------|---------------|-------------------|--------------|---------------|
| Spatial  | No            | Yes               | Yes          | Yes           |
| Data     | No            | Yes               | No           | No            |
| Material | No            | No                | No           | No            |












