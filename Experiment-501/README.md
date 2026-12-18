# Experiment-501 : Mini Project using QNX

# TEMPERATURE MONITORING AND MULTILEVEL ALERT SYSTEM USING QNX

## Student Details

| Item | Details |
|------|---------|
| Name | K Haritha |
| Register Number | 212224060096 |
| Project Title | Temperature Monitoring And Multi-Level Alert System Using QNX |
| Target Platform | Raspberry Pi 4 Model B - QNX Neutrino RTOS 8.0 |

---

## Scenario-Based Question

**Scenario:**

Temperature monitoring is essential in electronic equipment, industrial environments and storage systems. High temperatures can affect performance and cause overheating. Continuous manual monitoring is not always practical, and a basic warning system may not indicate different severity levels.

**Question:**

Develop a temperature monitoring and multi-level alert system using Raspberry Pi 4 Model B and QNX Neutrino RTOS 8.0. The system must read temperature and humidity from a DHT11 sensor using the GPIO resource manager through QNX message passing. Based on predefined temperature thresholds, the system must activate the green, blue or red LED to indicate normal, moderate or extreme heat conditions respectively. The measured temperature, humidity and corresponding status must be displayed on the console. The monitoring process must repeat continuously with a two-second delay.

---

## Hardware Requirements

| S.No | Component | Quantity | Purpose |
|------|-----------|----------|---------|
| 1 | Raspberry Pi 4 Model B | 1 | Runs QNX RTOS and the monitoring application |
| 2 | DHT11 Sensor Module | 1 | Measures temperature and humidity |
| 3 | Green LED | 1 | Indicates normal temperature |
| 4 | Blue LED | 1 | Indicates moderate temperature |
| 5 | Red LED | 1 | Indicates extreme heat |
| 6 | 330 Ohm Resistor | 3 | Limits current through the LEDs |
| 7 | Breadboard | 1 | Supports circuit connections |
| 8 | Jumper Wires | As required | Connects hardware components |
| 9 | Power Supply | 1 | Powers the Raspberry Pi |
| 10 | Ethernet Cable | 1 | Establishes network connectivity |
| 11 | Development Computer | 1 | Builds and deploys the QNX application |

---

## Software / Tools Required

- QNX Neutrino RTOS 8.0
- QNX Software Development Platform (SDP) 8.0
- QNX Momentics IDE
- QNX qcc cross-compiler toolchain
- Raspberry Pi GPIO Resource Manager
- C Programming Language
- QNX/POSIX standard libraries
- QNX Momentics Console

The DHT11 communication protocol is implemented directly in C without using an external sensor library.

---

## QNX Concepts Used

| QNX Concept / Function | Where and why it is used in your project |
|------------------------|------------------------------------------|
| QNX Neutrino RTOS | Provides a real-time operating environment for temperature monitoring. |
| Microkernel Architecture | Supports modularity and fault isolation by allowing hardware services to run separately from the application. |
| GPIO Resource Manager | Provides an interface between the C application and Raspberry Pi GPIO hardware through `/dev/gpio/msg`. |
| IPC - Message Passing | Enables communication between the application and GPIO resource manager. |
| `MsgSend()` | Sends GPIO configuration, read and write requests to the resource manager and receives replies. |
| Message Reply | The resource manager returns the operation status or requested GPIO value to the application. |
| `open()` | Opens the GPIO resource manager interface. |
| `close()` | Releases the GPIO resource manager connection. |
| `clock_gettime()` | Measures the duration of DHT11 signal pulses in microseconds. |
| `usleep()` | Generates the required sensor start signal. |
| `sleep()` | Provides a two-second delay between monitoring cycles. |
| GPIO Input and Output | Reads sensor data and controls the LED indicators. |

---

## Block Diagram / Circuit Connections

```mermaid
flowchart TD
    A[DHT11 Temperature and Humidity Sensor]
    B[GPIO Resource Manager]
    C[C Application]
    D[Temperature Threshold Analysis]
    E[Green LED - Normal]
    F[Blue LED - Moderate]
    G[Red LED - Extreme Heat]
    H[Console Output]

    A <-->|GPIO 4| B

    subgraph QNX["Raspberry Pi 4B - QNX Neutrino RTOS 8.0"]
        B <-->|IPC - MsgSend and Reply| C
        C --> D
        D -->|GPIO Control Request| C
        C --> H
    end

    B -->|GPIO 17| E
    B -->|GPIO 27| F
    B -->|GPIO 22| G
```

### Circuit Connections

| Component Pin | Connected To |
|---------------|--------------|
| DHT11 VCC | Raspberry Pi 3.3V - Pin 1 |
| DHT11 DATA | GPIO 4 - Pin 7 |
| DHT11 GND | Raspberry Pi GND |
| Green LED Anode | GPIO 17 - Pin 11 through 330 Ohm resistor |
| Blue LED Anode | GPIO 27 - Pin 13 through 330 Ohm resistor |
| Red LED Anode | GPIO 22 - Pin 15 through 330 Ohm resistor |
| All LED Cathodes | Raspberry Pi GND |

All components share a common ground. The DHT11 data line must have a pull-up to 3.3V, either through the sensor module's onboard resistor or an external resistor.

### Temperature Thresholds

| Temperature Range | Condition | Green LED | Blue LED | Red LED |
|-------------------|-----------|-----------|----------|---------|
| Below 30°C | Normal | ON | OFF | OFF |
| 30°C to below 40°C | Moderate | OFF | ON | OFF |
| 40°C and above | Extreme Heat | OFF | OFF | ON |
| Sensor Failure | Error | OFF | OFF | OFF |

---

## Algorithm

1. Start the program.
2. Open the GPIO resource manager using `/dev/gpio/msg`.
3. Configure the three LED GPIO pins as output pins.
4. Configure the DHT11 sensor GPIO pin as an input pin.
5. Initially switch OFF all the LEDs.
6. Send a start signal to the DHT11 sensor by holding the data pin LOW for 20 milliseconds.
7. Receive the 40-bit temperature and humidity data from the sensor.
8. Measure the duration of the signal pulses to identify logical 0 and 1.
9. Calculate and verify the checksum to ensure data integrity.
10. Extract the temperature and humidity values.
11. Display the measured values on the console.
12. If the temperature is below 30°C, turn ON the green LED.
13. If the temperature is between 30°C and below 40°C, turn ON the blue LED.
14. If the temperature is 40°C or above, turn ON the red LED.
15. If sensor communication fails, display an error message and switch OFF all LEDs.
16. Wait for two seconds and repeat the monitoring process.
17. If a GPIO output error terminates the loop, switch OFF the LEDs if possible and close the resource manager connection.
18. End the program on error.

---

## Program

### main.c

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <unistd.h>
#include <fcntl.h>
#include <time.h>
#include <sys/neutrino.h>
#include <sys/iomsg.h>
#include <sys/iomgr.h>

/* GPIO pins */
#define DHT11_PIN   4
#define GREEN_LED   17
#define BLUE_LED    27
#define RED_LED     22

/* Temperature thresholds */
#define NORMAL_TEMP 30.0f
#define HIGH_TEMP   40.0f

#define INPUT       0
#define OUTPUT      1
#define LOW         0
#define HIGH        1

/* QNX GPIO commands */
#define GPIO_MANAGER (_IOMGR_PRIVATE_BASE + 35)

#define GPIO_SET_MODE 0
#define GPIO_WRITE    2
#define GPIO_READ     3

static int gpio_fd = -1;

typedef struct
{
    struct _io_msg hdr;
    unsigned gpio;
    unsigned value;
} gpio_message_t;

/* Configure GPIO direction */
int gpio_mode(unsigned pin, unsigned mode)
{
    gpio_message_t msg = {0};

    msg.hdr.type = _IO_MSG;
    msg.hdr.mgrid = GPIO_MANAGER;
    msg.hdr.subtype = GPIO_SET_MODE;

    msg.gpio = pin;
    msg.value = mode;

    return MsgSend(gpio_fd, &msg,
                   sizeof(msg), NULL, 0);
}

/* Write GPIO output */
int gpio_write(unsigned pin, unsigned value)
{
    gpio_message_t msg = {0};

    msg.hdr.type = _IO_MSG;
    msg.hdr.mgrid = GPIO_MANAGER;
    msg.hdr.subtype = GPIO_WRITE;

    msg.gpio = pin;
    msg.value = value;

    return MsgSend(gpio_fd, &msg,
                   sizeof(msg), NULL, 0);
}

/* Read GPIO input */
int gpio_read(unsigned pin)
{
    gpio_message_t msg = {0};

    msg.hdr.type = _IO_MSG;
    msg.hdr.mgrid = GPIO_MANAGER;
    msg.hdr.subtype = GPIO_READ;

    msg.gpio = pin;
    msg.value = 1;

    if (MsgSend(gpio_fd, &msg, sizeof(msg),
                &msg, sizeof(msg)) != 0)
    {
        return -1;
    }

    return (int)msg.value;
}

/* Time in microseconds */
uint64_t micros(void)
{
    struct timespec ts;

    clock_gettime(CLOCK_MONOTONIC, &ts);

    return (uint64_t)ts.tv_sec * 1000000ULL
           + ts.tv_nsec / 1000ULL;
}

/* Wait for GPIO signal */
int wait_level(int level, unsigned timeout_us)
{
    uint64_t start = micros();

    while (1)
    {
        int state = gpio_read(DHT11_PIN);

        if (state < 0)
            return -1;

        if (state == level)
            return 0;

        if (micros() - start >= timeout_us)
            return -1;
    }
}

/* Read DHT11 temperature and humidity */
int dht11_read(float *temperature,
               float *humidity)
{
    uint8_t data[5] = {0};
    uint64_t start;
    uint64_t duration;

    /* Send start signal */
    if (gpio_mode(DHT11_PIN, OUTPUT) != 0)
        return -1;

    if (gpio_write(DHT11_PIN, LOW) != 0)
        return -1;

    usleep(20000);

    /* Release DATA pin */
    if (gpio_mode(DHT11_PIN, INPUT) != 0)
        return -1;

    /* Wait for DHT11 response */
    if (wait_level(LOW, 200) != 0)
        return -1;

    if (wait_level(HIGH, 200) != 0)
        return -1;

    if (wait_level(LOW, 200) != 0)
        return -1;

    /* Receive 40 bits */
    for (int i = 0; i < 40; i++)
    {
        if (wait_level(HIGH, 150) != 0)
            return -1;

        start = micros();

        if (wait_level(LOW, 150) != 0)
            return -1;

        duration = micros() - start;

        data[i / 8] <<= 1;

        if (duration > 45)
        {
            data[i / 8] |= 1;
        }
    }

    /* Check sensor data */
    uint8_t checksum =
        (uint8_t)(data[0] + data[1] +
                  data[2] + data[3]);

    if (checksum != data[4])
        return -2;

    *humidity = data[0] + data[1] / 10.0f;

    *temperature =
        (data[2] & 0x7F) + data[3] / 10.0f;

    if (data[2] & 0x80)
        *temperature = -*temperature;

    return 0;
}

/* Control the three LEDs */
int set_leds(int green, int blue, int red)
{
    int error = 0;

    error |= gpio_write(GREEN_LED, green);
    error |= gpio_write(BLUE_LED, blue);
    error |= gpio_write(RED_LED, red);

    return error;
}

/* Main program */
int main(void)
{
    float temperature = 0.0f;
    float humidity = 0.0f;
    int status;

    setvbuf(stdout, NULL, _IONBF, 0);

    printf("================================\n");
    printf(" TEMPERATURE MONITORING SYSTEM\n");
    printf(" Raspberry Pi - QNX RTOS\n");
    printf("================================\n");

    /* Open GPIO resource manager */
    gpio_fd = open("/dev/gpio/msg", O_RDWR);

    if (gpio_fd < 0)
    {
        perror("GPIO open failed");
        return EXIT_FAILURE;
    }

    /* Initialize GPIO pins */
    if (gpio_mode(GREEN_LED, OUTPUT) != 0 ||
        gpio_mode(BLUE_LED, OUTPUT) != 0 ||
        gpio_mode(RED_LED, OUTPUT) != 0 ||
        gpio_mode(DHT11_PIN, INPUT) != 0)
    {
        printf("GPIO initialization failed\n");

        close(gpio_fd);
        return EXIT_FAILURE;
    }

    /* Initially all LEDs OFF */
    if (set_leds(LOW, LOW, LOW) != 0)
    {
        printf("GPIO output failed\n");
        close(gpio_fd);
        return EXIT_FAILURE;
    }

    sleep(2);

    while (1)
    {
        status = dht11_read(&temperature,
                            &humidity);

        if (status != 0)
        {
            printf("DHT11 reading failed: %d\n",
                   status);

            /* Switch off LEDs on sensor failure */
            if (set_leds(LOW, LOW, LOW) != 0)
                break;

            sleep(2);
            continue;
        }

        printf("\nTemperature : %.1f C\n",
               temperature);

        printf("Humidity    : %.1f %%\n",
               humidity);

        if (temperature < NORMAL_TEMP)
        {
            status = set_leds(HIGH, LOW, LOW);

            printf("Status: NORMAL\n");
            printf("GREEN LED ON\n");
        }
        else if (temperature < HIGH_TEMP)
        {
            status = set_leds(LOW, HIGH, LOW);

            printf("Status: MODERATE\n");
            printf("BLUE LED ON\n");
        }
        else
        {
            status = set_leds(LOW, LOW, HIGH);

            printf("Status: EXTREME HEAT\n");
            printf("RED LED ON\n");
        }

        if (status != 0)
        {
            printf("GPIO output failed\n");
            break;
        }

        sleep(2);
    }

    set_leds(LOW, LOW, LOW);

    close(gpio_fd);

    return EXIT_FAILURE;
}
```

---

## Project Source Code Access

| Item | Details |
|------|---------|
| GitHub Repository Link | https://github.com/harithakanakam7/RTOS-Using-QNX |
| Branch | main |
| Folder with the source code | Experiment-501 |

**Files in the repository**

| File / Folder | Description |
|---------------|-------------|
| main.c | Contains the complete temperature monitoring and LED control program |
| README.md | Contains the project documentation, algorithm, program and results |
| hardware_setup.jpg | Contains the photograph of the hardware implementation |

**Get the code**

```bash
git clone https://github.com/harithakanakam7/RTOS-Using-QNX.git
cd RTOS-Using-QNX/Experiment-501
```

**Build and run on QNX**

Build the project using QNX Momentics IDE with the AArch64 target configuration or use the following command in the configured QNX SDP development environment:

```bash
qcc -Vgcc_ntoaarch64le -o temperature_monitor main.c
```

Transfer the executable to the Raspberry Pi running QNX Neutrino RTOS.

Ensure that the compatible GPIO resource manager is running and the application has permission to access `/dev/gpio/msg`.

Run the following commands on the QNX target:

```bash
chmod +x temperature_monitor
./temperature_monitor
```

---

## Sample Output

### Expected Console Output

```text
================================
 TEMPERATURE MONITORING SYSTEM
 Raspberry Pi - QNX RTOS
================================

Temperature : 27.0 C
Humidity    : 60.0 %
Status: NORMAL
GREEN LED ON

Temperature : 35.0 C
Humidity    : 58.0 %
Status: MODERATE
BLUE LED ON

Temperature : 42.0 C
Humidity    : 55.0 %
Status: EXTREME HEAT
RED LED ON
```

---

## Output

### Hardware Setup

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/3e3ced65-f793-4728-a922-e25a30a191f9" />


The hardware setup consists of a Raspberry Pi 4 Model B, DHT11 temperature and humidity sensor, and three LED indicators. The green, blue and red LEDs represent normal, moderate and extreme heat conditions respectively.

---

## Result

A Temperature Monitoring and Multi-Level Alert System was developed using Raspberry Pi 4 Model B and QNX Neutrino RTOS 8.0. The application uses QNX IPC and the GPIO resource manager to monitor temperature and humidity and provide three levels of visual temperature alerts.

---
