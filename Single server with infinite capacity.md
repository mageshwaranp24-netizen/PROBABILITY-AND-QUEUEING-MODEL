# Single server with infinite capacity (M/M/1):(oo/FIFO)

## Date :18-11-2026
## Name : MAGESHWARAN P
## Register Number :212225230161

## Aim :
To find (a) average number of materials in the system (b) average number of materials in the conveyor (c) waiting time of each material in the system (d) waiting time of each material in the conveyor, if the arrival  of materials follow poisson process with the mean interval time 12 seconds, serivice time of lathe machine follows exponential distribution with mean serice time 1 second and average service time of robot is 7seconds.

## Software required :
Visual components and Python

## Theory:
Queuing are the most frequently encountered problems in everyday life. For example, queue at a cafeteria, library, bank, etc. Common to all of these cases are the arrivals of objects requiring service and the attendant delays when the service mechanism is busy. Waiting lines cannot be eliminated completely, but suitable techniques can be used to reduce the waiting time of an object in the system. A long waiting line may result in loss of customers to an organization. Waiting time can be reduced by providing additional service facilities, but it may result in an increase in the idle time of the service mechanism.

![image](1.png)

This is a queuing model in which the arrival is Marcovian and departure distribution is also Marcovian,number of server is one and size of the queue is also Marcovian,no.of server is one and size of the queue is infinite and service discipline is 1st come 1st serve(FCFS) and the calling source is also finite.

## Procedure :

![imAGE](2.png)



## Experiment:


 
## Program
```
arr_time = float(input("Enter the mean inter arrival time of objects from Feeder (in secs): "))

ser_time = float(input("Enter the mean inter service time of Lathe Machine (in secs): "))

Robot_time = float(input("Enter the Additional time taken for the Robot (in secs): "))

lam = 1 / arr_time
mu = 1 / (ser_time + Robot_time)

print("----------------------------------------------------------")
print("Single Server with Infinite Capacity - (M/M/1): (∞/FIFO)")
print("----------------------------------------------------------")

print("The mean arrival rate per second : %.2f" % lam)
print("The mean service rate per second : %.2f" % mu)

if lam < mu:

    Ls = lam / (mu - lam)
    Lq = Ls - lam / mu
    Ws = Ls / lam
    Wq = Lq / lam

    print("Average number of objects in the system : %.2f" % Ls)

    print("Average number of objects in the conveyor : %.2f" % Lq)

    print("Average waiting time of an object in the system : %.2f secs" % Ws)

    print("Average waiting time of an object in the conveyor : %.2f secs" % Wq)

    print("Probability that the system is busy : %.2f" % (lam / mu))

    print("Probability that the system is empty : %.2f" % (1 - lam / mu))

else:
    print("Warning! Objects Overflow will happen in the conveyor")

print("----------------------------------------------------------")
```
## Output :

<img width="802" height="337" alt="Screenshot 2026-12-07 161737" src="https://github.com/user-attachments/assets/34a34b96-41c7-4e03-a788-982fa2108de0" />


## Result :
 Thus the program was successfully executed.
