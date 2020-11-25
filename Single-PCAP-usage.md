# Overview

nPrintML can create a full machine learning traffic analysis pipeline from a single PCAP and list of labels. Below we walk through several examples of nPrintML with a pcap `test.pcap` and label file `labels.txt`

## Label Files

Label files must always have the same csv structure. The header of the CSV should always be `Item,Label`. An example label file for IP addresses:

```
Item,Label
1.2.3.4,device_type1
2.3.4.5,device_type1
4.5.6.7,device_type2
5.6.7.8,device_type3
```
## Basic Usage

nPrintML has two feature aggregators, which group traffic based on the input method. When using a single PCAP as input we always use the `index` aggregator, which tells nPrintML to aggregate features based on the index of the nPrint file that is created in the pipeline. We also always need to pass labels and traffic to nPrintML, as it is a supervised learning platform.

`nPrintml -a index -L labels.txt -P test.pcap`

The above command will run nPrint on the file test.pcap, create an AutoML pipeline using the labels provided, train multiple models, evaluate the models, and output each model and test results, including ROC and PR curves. By default, nPrint doesn't actually print any of the packet, just the index. We need to also pass the protocols that we want nPrint to output. For example, if we wanted to use IP and TCP headers in our traffic analysis pipeline we would run:

`nPrintml -a index -L labels.txt -P test.pcap -4 -t`

All flags are passed directly to nPrint, so any configuration nPrint supports will be passed along. 

## Indexes

every nPrint is a csv file with a specific index. This allows us to load nPrints as dataframes and join labels on the index of the nPrint. By default, the index of each nPrint file is the source IP of each packet in the file. Other options include source ports, destination ports, and flows. 

We can create a traffic analysis pipeline based on different indexes by simply passing the specific index flag to nPrintML, which is passed to nPrint. For example, lets say we have a list of port labels that we want to do traffic analysis on, instead of IP addresses. All that is needed is a new label file

```
Item,Label
80,http
443,https
```

and calling nPrintML with the correct indexing.

`nPrintml -a index -L labels.txt -P test.pcap -4 -t --write-index 3`

The full list of available indexes to join on is below.

```
0: source IP (default)
1: destination IP
2: source port
3: destination port
4: flow (5-tuple)
```

## Multi-packet samples

By default, nPrintML performs per-packet machine learning, meaning **every packet is a single sample**. In some cases, we may want to group sets of packets together as a single sample for our machine learning pipeline. nPrintML supports this use case with a single flag. For example, we can run the same traffic analysis pipeline as before while combining every 10 packets into a single sample.

`nPrintml -a index -L labels.txt -P test.pcap -4 -t --sample-size 10`

Now, packets for a given label will be grouped into 10 packet samples (in time order).
