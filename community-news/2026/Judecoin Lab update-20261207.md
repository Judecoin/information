# Judecoin Lab Update #20261207

Date: December 7, 2026

Category: News

JMQ Service Node Communication Update

JudeMQ (JMQ) provides messaging and authentication for communication between Judecoin service nodes. This technical note describes an update that refreshes JMQ's active service node public key set when uptime proofs arrive, without waiting for a new block.

The update addresses a network bootstrap edge case observed in testing. When a network initially has no service nodes and subsequently reaches the threshold for Pulse, block production requires communication between service nodes. Previously, refreshing JMQ's active public key set depended on new blocks being added. This could prevent newly added nodes from communicating, leaving Pulse block production unable to start.

Refreshing the active public key set when uptime proofs arrive removes this circular dependency and supports service node communication during the transition to Pulse block production.
