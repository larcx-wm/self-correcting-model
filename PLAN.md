# Self correcting model

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
A deployed world model that keeps correcting itself from its own wrong predictions at a site, without forgetting, and tests each update first.

## Has anyone done it?
Nearly. The pieces exist, but not as one product for world models: Aleph Digital sells physics-based plant models that recalibrate when they drift, Diligent Robotics retrains its own hospital robots' world model on fleet data, and many 2026 papers do the correction step, but I found nobody selling automatic correction for world models with proof that old skills survive each update.

## What is still missing
Evidence from deployed robots over weeks that the world model was corrected from its own errors, kept its old skills, and passed a fixed test before each update went live. I found no published figures from Diligent, and nobody selling this for world models.

## The simplest thing people would do instead
Log failures, retrain continuously or on a schedule and test before release, as warehouse robot firms on the Encord panel describe; or start from a stronger base model that adapts from minutes of demonstrations, such as Generalist's GEN-1.5.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
