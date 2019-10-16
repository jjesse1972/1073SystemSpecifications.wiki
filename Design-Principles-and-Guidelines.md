=1073 Robot Reference Architecture / Standard Design Requirements=
1073 Systems Team


=Purpose:=
	The purpose of this document is to provide a collection of standard design requirements that generally apply to all competition robot systems built by team 1073 regardless of the specifics of the contest. By specifying and following these standard design requirements and eliminating superfluous variations between robots we can work much faster and in parallel between all technical teams and avoid miscommunications, misunderstandings and design practices that don’t allow us to take maximum advantage of the skills and capabilities of our whole technical team.

	This document should be reviewed and updated immediately each year upon the issuance of new game rules. This review of the standard design requirements against game manual rules helps keep the standard accurate and shows how valuable it is because we will immediately know if any of our standard robot elements are missing.

	The design intent of the standard design requirements is to provide for standard ways of building our robot systems that help make them robust, easily maintained, easily debugged and allow them to support basic autonomy features and automatic driver and operator assist features whenever possible. These features allow software to speed up the scoring of points in games. These features help us build, test, debug and compete bringing all our technical groups knowledge and experience to bear at the same time.

	Superfluous variation of wiring, ID assignment, network address assignment, sensor presence, etc. just slows the team down, makes it harder to teach rookies (each robot is a unicorn of exceptions), and debug during competitions when seconds count.



Core Electrical System: Follows requirements of game manual rules but also adds the following elements that are always present.

	= Radio VRM is used *ONLY* for the Radio and Bling power.
	= Radio power is provided through the PoE cable and secondarily through the barrel connector. (double power)
	= System always includes industrial ethernet switch (100Mbps) with wide voltage-range operation for minimal brownout powered from separate PDP port
		= Ethernet switch power is a 5A snap fuse protected PDP port, over 18Gua wire
		= Rationale: This supports robust co-processor expansion on the robot and trivial/fast debugging of co-processors, radios and Rio in the pits or in queue with a single cable.
	= Co-Processor modules are powered directly from separate PDP ports as custom circuits and include a *local* regulator for power. They are not powered from VRMs. 5V modules can often be powered by this part: https://www.pololu.com/product/2574 for brown-out free operation. Co-processor modules are powered from a 5A snap fuse protected PDP port, over 18Gua wire.

	= Power wires from the PDP to load devices will be twisted into a tight twist with an electric driver/screwdriver before being installed  on robot. All long runs of power cables must be fully twisted.

	= Motor controller modules are to *always* be placed directly adjacent to the motor they control. Motor leads to motor controller should be a minimal possible length. Power leads from PDP to motor controller should be twisted. This is especially important for CAN based motor controllers which also offer limit switch and encoder inputs that are then directly adjacent to the mechanism they are controlling.

	= Motor controller modules for mechanisms that are far away from the PDP should be routed as CAN harnessing + power leads to motor modules. The modules should be *on* or directly adjacent to the remote mechanism they are controlling with minimal length motor-side wires. Never mount a motor controller in the base of the robot and run long motor leads out to a remote motor.

	= Essentially First offers us a robot control system that is “Network + Power” this is how all high-end systems are designed. We should use it and make our robot intrinsically modular by routing “Network + Power” to where it is needed and not sticking all motor controllers into the chassis. This has other secondary benefits: It allows a mechanism to be prototyped on the bench and run by a roadkill system /w RIO and PDP. It can be completely tested without taking up a robot and then (if it follows conventions) mounted with confidence and controlled easily. It allows mechanisms to be removed for
repair and quickly replaced in competition while broken mechanisms are tested, etc. 



CAN ID Assignment Rules:
	= PDP Reserved: CAN ID = 0
	= PCM Reserved: CAN ID = 1
	= Primary Drive System: CAN ID = [4,5,6,7,8,9,10,11]
		= When Take Drive: CAN ID [4,6,8,10] = Left side motors, CAN ID [5,7,9,11] = Right side motors.
	= Main Mechanism: CAN ID = [12, 13, 14, 15, 16]
	= Secondary Mechanism: CAN ID = [ 17, 18, 19, 20, 21]
	= Tertiary Mechanism: CAN ID = [22, 23, 24, 25]


IP Address Assignment Rules:
	= Fixed IP addresses on all robot and drive-station systems as allowed by rules.
	= Robot Network is 10.10.73.xxx
	= Robot Network Netmask is 255.0.0.0
	= IP addressing is IPV4 *only*
	= Radio IP: 10.10.73.1
	= RIO IP: 10.10.73.2
	= Primary Co-Processor IP: 10.10.73.3
	= Secondary Co-Processor IP: 10.10.73.4
	= Drive Station IP: 10.10.73.10

IP Port Assignment Rules: Follows requirements of game manual rules.
	= Video Feedback Stream #1 IP-Port 5801, UDP
	= Video Feedback Stream #2 IP-Port 5802, UDP
	= Video Feedback Stream #3 IP-Port 5803, UDP


Network Tables Design Rules:
	= The primary network table server is on the RIO by default / design of WPILib.
	= Telemetry from robot-side subsystems is loaded into this network table server at 10.10.73.2 on the robot.
	= Co-processors (like vision) will provide rate-limited data updates into separate tables using the RIO default server to limit load.
		= This will make vision data or other co-processor sensor data available to robot commands on the RIO.
		= Individual subsystems should provide a documented network table interface (names/types of data items).

	= When sending many values that are numerical, use the Array functionality of network tables rather than converting to/from strings
	which is inefficient.



Minimal Sensing:
	= RIO always has FRC Gyro module installed for rotational rate sensing
	= Drive systems always have encoders on primary controllers, using Talon SRX or Spark MAX encoder inputs.
		= Rationale: This supports closed loop driving and odometry which are the foundation of autonomy and auto-assist functionality.

	= Wherever possible on a mechanism we should have encoder feedback because this allows positional and velocity closed loop control
		of the mechanism.

	= Wherever possible on a mechanism we should have limit switches wired into the motor controller or RIO over dedicated wires. This
		allows motor/hardware protection to be set directly in motor controllers or robot software to prevent mechanism damage and
		save time during competition season. The limit switches also allow “zeroing” encoder-based position sensors at one extreme
		of motion. These enable autonomy and autonomous assist code which speeds up drivers and operators during comps.


Bling Support:
	= Bling is an invaluable debugging aid and indicator for operator and driver during matches and also helps build our visual appeal and brand.
	= RIO directly controls bling from SPI port or MXP port.
	= Bling is powered from the primary VRM 5V, 2A port. This will limit the maximum amount of standard bling lighting that can be employed.
	= Bling interconnect is fragile and must be properly insulated from the chassis and other electrical elements at all junctions. A standard
	locking 4-pin connector setup will be adopted to connect all bling segments in the robot.


Vision Co-Processor:
	= The new standard vision co-processor is the Nanovision module. A Jetson Nano based board following co-processor rules above and
	using Jetson / Raspberry-Pi compatible primary camera module.
	= It can also take in additional low-cost USB webcam modules.
	= The Vision Co-Processor is an Ethernet + Power device run from a dedicated PDP port with a 5A snap circuit breaker.
	= The vision-co processor is assigned IP Address 10.10.73.3
	= The vision-co processor uses local brownout-resistant power regulation:  https://www.pololu.com/product/2574 
	= This allows 1 primary 60fps driving camera and up to 3 more lower-fidelity USP webcams to all be processed and stream video to drivers/operators.
	= The primary driving camera will be 160degree FOV or greater and provide 640x360 compressed video.
	= The Vision Co-Processor streams back H.264 compressed video over UDP packets for maximum radio/FMS network robustness to the driver station.






