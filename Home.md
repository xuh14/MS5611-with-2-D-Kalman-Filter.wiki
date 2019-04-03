Welcome to the MS5611-with-2-D-Kalman-Filter wiki!

## Pre acknowledgement:

Barometer-MS5611 is a chip that measures the atmosphere pressure data that can achieve accuracy of 0.012 mbar.
Due to the fact that pressure will drop when altitude increases,
![](https://github.com/xuh14/MS5611-with-2-D-Kalman-Filter/blob/master/MS5611_KAL/al%20graph.PNG)
Altitude can be calculated from barometric equation below(from wiki.)
![](https://github.com/xuh14/MS5611-with-2-D-Kalman-Filter/blob/master/MS5611_KAL/al.PNG)

## Goals:

However, because many chips like MS5611 even though have relatively high pressure measurement accuracy, the raw altitude output calculated from the equation can not be trusted fro applications such as multiroter altitude control due to its fluctuations. Therefore, The specific task for this library is to generate a steady altitude data from I2C connection with 
data processing to help implement the altitude hold feature of a Multiroter.

## Steps and Test Output:

From datasheet, altitude generated from MS5611 raw pressure data has a standard deviation of 0.1m while the tested result has standard deviation of 0.2m. The data, as shown below, has the trend of a normal distribution around the mean value. Therefore, for steady control of a multiroter, some filters will be needed to process the raw data to prevent the multiroter from jumping up and down. 
![](https://github.com/xuh14/MS5611-with-2-D-Kalman-Filter/blob/master/MS5611_KAL/out.PNG)

Raw data is displayed as blue line while Kalman and Array output are displayed as red and green separately. Here, the circular array filter uses the mean of the array as the output, which the array size can be set by user. We can notice it does smooth the curve while causing some latency, Kalman filter is also implemented to make use of the accelerometer that most multiroter has onboard. The equations used for Kalman filter is shown below.
![](https://github.com/xuh14/MS5611-with-2-D-Kalman-Filter/blob/master/MS5611_KAL/kalman.PNG)

Here, acceloremter is intended to be used as an estimation of the current altitude from equation X = Vo*t+ 1/2*a*t^2. The 
system equation of the Kalman implementation is a 1-d equation that only contains acceleration update but not velocity. 
Users will need to provide pre-calculated velocity into the function.

## Failures and Updates:

In real testing, this approach of fusing the accelerometer has failed. The reason is mainly due to signal noise in discrete signal processing as the drift altitude or velocity will be cumulative and has drift of 1m every 3s. Instead, a P
controller is added into the update equation. By using last stage barometer's raw altitude data as the estimation and the 
current state as the measurement data, a P controller can be used to adjust the smoothness of the data using the error, 
measurement - estimation, times the adjustable gain. In the program, 0.1 is used. The resulted output is shown as above red lines. It can be seen that Kalman output has less latency while maintaining the smoothness compared with the array output. 
## Discussion:
To compare between the array and the Kalman filter. because the processing time of the Kalman algorithm will not change even when P gain for Kalman is altered by user, Kalman output would be a better choice than the circular array derived that processing time for array will increase when increases the size for better performance.

## Cost & Power consumption:
Cost:
Arduino Uno - $11.86
MS5611 - $14
Total cost: $25.86

Power consumption:
Arduino - 23μA
MS5611 - 12.5μA
Total: 35.5μA

## Demo Video:
<video src="https://github.com/xuh14/MS5611-with-2-D-Kalman-Filter/blob/master/MS5611_KAL/demo.mp4" width="320" height="200" controls preload></video>
