# Assassin’s Creed VR — project status

[← Project page](../README.md) · [Flat2VR testing & discussion](https://discord.gg/P4q9zt7ek)

Reviewed **14 November 2026**. Documented branch: **DX10 OpenXR variants / November 14 grip branch**.

## What has been checked

- The rebuilt-grip candidate passed 32 real-game/XR Sim checks across two Acre ledges, hand transfer, pull-up, landing, original enemy grab/throw and sword contact.
- The later hanging-camera candidate passed its main 29-check camera/climbing route. Its additional combat cleanup result remains separate.

## Follow-up tests reviewed 16 November 2026

The November 15 climbing test exercised progressive load transfer and release in XR Sim with data from original climb poses. The HumanGround recovery test returned one guard from a sword-induced fall through the original get-up to idle. Return to full combat and physical headset use remain open.

Verification records used for this section

- `AC1VR_CLIMB_ANIMATION_SUPPORT_20261115.txt`
- `AC1VR_HUMANGROUND_RECOVERY_20261115.txt`

## Current limits

- Latest climbing/camera changes need physical-headset comfort validation; two tested ledges do not establish support for every city surface.
- Historical startup/load failures and the additional combat-test restoration issue remain documented development questions.

## Separate experimental work

- Loaded hanging-camera response, sword alignment and broader interaction coverage are active local experiments alongside preserved test variants.

## Build access

Ask for the current complete test package in the game’s Flat2VR thread. A local build record does not by itself mean a file has been uploaded to this repository’s Releases.

## Documentation basis

This overview was reconciled against the project’s recorded package notes and validation records. The following names identify the records reviewed; they are not download links:

- `AC1VR_GRIP_REBUILT_20261114.md`
- `AC1VR_HANG_CAMERA_20261114.md`
- `AC1VR OpenXR exact-EXE variant package checks`

Game execution, simulator validation and physical-headset feedback are reported separately above. Features from a separate experimental branch are identified explicitly.

## Кратко по-русски

Экспериментальная VR-ветка Assassin’s Creed PC/DX10 от Monsterdeadwood: обзор от первого лица шлемом, руки от контроллеров, лазание за уступы и взаимодействие мечом с родными системами игры.

- Последним изменениям лазания и камеры нужна проверка удобства в физическом шлеме; два уступа не подтверждают все поверхности городов.
- Исторические сбои запуска/загрузки и восстановление после дополнительного боевого теста остаются открытыми вопросами.
