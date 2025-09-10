```
#include <LibBBRemotes.h>
#include <MCS/ESP/BBRMESPProtocol.h>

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