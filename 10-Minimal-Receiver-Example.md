We start with the receiver, as it's the easiest - we don't do any active pairing here, it just sits and waits to be paired and starts working once it is. Here is the total code:

```
#include <LibBBRemotes.h>
using namespace bb::rmt;

MESPProtocol protocol;
Receiver *rx = nullptr;

float speed=0, turn=0;
uint8_t speedInputID, turnInputID;

void dataFinishedCB(const NodeAddr& addr, uint8_t seqnum) {
  Serial.printf("Speed: %f Turn: %f Seqnum: %d\n", speed, turn, seqnum);
}

void timeoutCB(const NodeAddr& addr) {
  Serial.printf("Timeout!\n");
  // Would stop the drive motors here
}

void setup() {
  Serial.begin(2000000);
  protocol.init("Receiver");
  rx = protocol.createReceiver();
  if(rx == nullptr) {
    Serial.printf("Error: Could not create receiver!\n");
    while(true);
  }

  speedInputID = rx->addInput(INPUT_SPEED, speed);
  turnInputID = rx->addInput(INPUT_TURN_RATE, turn);

  rx->addMix(speedInputID, AxisMix(0, INTERP_LIN_CENTERED));
  rx->addMix(turnInputID, AxisMix(1, INTERP_LIN_CENTERED));

  rx->setDataFinishedCallback(dataFinishedCB);
  rx->setTimeoutCallback(timeoutCB);
}

void loop() {
  protocol.step();
  delay(5);
}
```

Let's dissect it one by one.

```
#include <LibBBRemotes.h>
using namespace bb::rmt;
```

Here we include `LibBBRemotes.h`, the basic header file for the library. We also say we want to use everything within the namespace `bb::rmt` without always having to add that as a prefix to the relevant library classes -- just a shortcut.

```
MESPProtocol protocol;
Receiver *rx = nullptr;
```

We declare the [**Protocol**](https://github.com/bjoerngiesler/BBRemotes/wiki/02-Concepts#protocols). Being the receiver, we commit to using a specific protocol. Here, it's `MESPProtocol`, i.e. the Monaco protocol using ESPNow as transport. We also declare the variable `rx` as pointer to our `Receiver` object, and initialize it with `nullptr` (i.e. invalid so far).

```
float speed=0, turn=0;
uint8_t speedInputID, turnInputID;
```

In this simple example, we only want to handle two [**Inputs**](https://github.com/bjoerngiesler/BBRemotes/wiki/02-Concepts#inputs) -- speed and turn. The values for each of these inputs are stored in the `float` variables we declare. (We could also opt to have a function called every time these are updated -- more on that later.) Each **Input** also gets a numeric ID, for those we also declare variables.

```
void dataFinishedCB(const NodeAddr& addr, uint8_t seqnum) {
  Serial.printf("Speed: %f Turn: %f Seqnum: %d\n", speed, turn, seqnum);
}

void timeoutCB(const NodeAddr& addr) {
  Serial.printf("Timeout!\n");
  // Would stop the drive motors here
}
```

We declare two **callback functions**. We will later ask the library to call the first one, `dataFinishedCB()`, whenever all data coming from the transmitter has been processed, and to call the second one, `timeoutCB()`, whenever no data has been received from the transmitter for a while (network problems, out of range, battery flat or similar).

```
void setup() {
  Serial.begin(2000000);
  protocol.init("Receiver");
  rx = protocol.createReceiver();
  if(rx == nullptr) {
    Serial.printf("Error: Could not create receiver!\n");
    while(true);
  }
```

Here we initialize the Serial port. We then initialize the **Protocol**, passing the node name we want our receiver to be known as (inventively called "Receiver" here). Finally we ask the protocol to create a receiver object for us. This shouldn't fail, but if it does we stop here by going into an endless loop.

```
  speedInputID = rx->addInput(INPUT_SPEED, speed);
  turnInputID = rx->addInput(INPUT_TURN_RATE, turn);
```

This is where it gets interesting. We ask the newly created receiver object, `rx`, to add two inputs to its initially empty list. `addInput()` gets the name for the input as the first argument, and the variable to store the input value in as the second argument. We use names the library conven