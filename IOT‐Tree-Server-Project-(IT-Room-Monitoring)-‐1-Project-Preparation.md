​This article is the second in a series of project articles. If you need to understand the overall situation, please refer to 

[IOT‐Tree Server Project (IT Room Monitoring) ‐ 0 overall description](https://github.com/bambooww/iot-tree/wiki/IOT%E2%80%90Tree-Server-Project-(IT-Room-Monitoring)-%E2%80%90-0-overall-description)

Before the project, we need to do some preparation work, including:

1. Determine the installation location of the equipment

2. Production of monitoring box (including some necessary auxiliary accessories)

# 1. Equipment installation location

The large equipment such as air conditioning and UPS on site are of course determined by the user, and for those who implement them, it is just a matter of cable routing.

In fact, the computer room environment is different from the general industrial environment - the environment is really great! Not only is the anti-static floor of the computer room empty and close, but it is also convenient for wiring. Moreover, the temperature and humidity in the computer room are ideal, and there are no other strange factors to consider. (Industrial sites may not only be far away, but the environment may also be extremely harsh. Your equipment is likely to operate in low or high temperature environments, and you may also need to consider waterproofing, salt spray resistance, and other erosion. The wiring between your equipment may also be subject to various interferences, and you may even have to consider preventing mice from biting you.)

This computer room monitoring has specific locations for 4 AC current modules, 1 temperature and humidity sensor, and 2 water leakage sensors. Among them, the current module is installed uniformly in the cabinet of the UPS host by installing a standard 86 rail.

The temperature and humidity sensor and water leakage sensor module are installed in the cabinet farthest from the air conditioner (the water leakage sensor module also needs to be connected to the water leakage rope, so the position is relatively flexible).

So the remaining AD conversion modules, serial servers, and other contents can be unified into one monitoring box. Of course, because the sensors on site require 12V or 24V DC power supply, this monitoring box is also equipped with an AC-DC power module.

# 2 Design and production of monitoring box 2

## 2.1 Selection of shell

For the vast majority of automatic monitoring sites, monitoring boxes are required, and the enclosures of these monitoring boxes need to be selected according to the protection level of the site (for example, some installation locations require rain protection).

The project I participated in selected a housing with a standard rack width that can be installed due to special user requirements - a height of up to 6U. This housing is composed of two 3U housings combined.

​## 2.2 Selection of power conversion module

I have chosen two power conversion modules, one is 220VAC-24VDC and the other is 220VAC-12VDC. The reason for choosing these two voltages is to meet the power supply needs of different modules, which will be explained in detail when connecting sensors later.

For general industrial sites, it is recommended to install an isolation transformer with sufficient power at the 220V AC input end (i.e. both input and output are 220V AC). The advantage of this is that it can physically disconnect the monitoring equipment from the AC power on the industrial site, which is not only safer but also has a certain anti-interference ability.

Due to the fact that the monitoring box in this project is powered directly from the UPS, the power supply environment is very friendly, so there is no need for an isolation transformer.

## 2.3 Layout of internal equipment in the monitoring box

Since the sensors are not in this monitoring box, it is necessary to place an AD conversion module, a serial server module, and of course, an air switch and some wiring terminals in this monitoring box.

I intended to briefly explain the circuit inside the box in this chapter. But upon careful consideration, these circuits will also be related to sensor docking in the future, and the circuits inside the box are really simple. So this chapter only provides a brief explanation of the power supply part.

The following picture is a photo of the box we have made, with the power supply part on the right.

<img width="687" height="381" alt="image" src="https://github.com/user-attachments/assets/768828c8-c9d8-4790-8923-1fbb14e6f074" />

## 2.4 Power Supply Circuit

<img width="488" height="537" alt="image" src="https://github.com/user-attachments/assets/ad4b1f95-ef8d-47ad-b568-46f3c382307b" />

The power supply circuit is very simple. The external 220V AC live wire L and neutral wire N are input to the lower end of the air switch. The live wire and neutral wire on the other end of the air switch are connected in parallel with two power modules, so that the two power modules are prepared with 24V and 12V DC power for the module inside the box and the sensor module.

In fact, the chassis should also be connected to the ground wire (earth), and this ground wire should be connected to the chassis shell.

# 3 Other preparatory work

This project is very simple. Just complete the monitoring box and you are basically ready for the preparation work. Before going to the site, you may also need some of the following content

## 3.1 Tools

I won't mention the basic wiring tools, but the following two tools are necessary.

1 multimeter

You can feel that you like to choose this, and my suggestion is to choose something reliable. I chose the lowest end Fluke brand, which at least brought me peace of mind on site. At least this brand has never disappointed me.

2 USB to RS232/RS485 conversion cable

Due to the fact that most on-site devices provide RS485 interfaces, I usually directly connect them to a computer for testing. The best conversion line I have ever used is z-tek. From my experience using it, this thing doesn't cost much, so don't save money and cause trouble on site.

## 3.2 Computers and software

A laptop is necessary, you can choose it yourself.

For this project, in addition to IOT-Tree (which I used), a ModScan software can be prepared for quick testing of the Modbus protocol. 

Alright, that's all for the project preparation. Follow me to the site and complete the project step by step.