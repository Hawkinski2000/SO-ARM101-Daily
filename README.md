# SO-ARM101-Daily

Daily build-log for the SO-ARM101. Updating every day, no exceptions, while working through NVIDIA's [Train an SO-101 Robot From Sim-to-Real With NVIDIA Isaac](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/index.html#) course. Public accountability to keep me on track.

## Log

### [Date]

- What I did:
- What I learned:
- What's next:

---

### 2026-08-01

- What I did:
  - I created this repository and README.
  - [Clone the Repository](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/06-get-the-code.html#clone-the-repository): I added files from the [Sim-to-Real-SO-101-Workshop](https://github.com/isaac-sim/Sim-to-Real-SO-101-Workshop) repository.
  - [Build the Teleop and Simulation Container](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/06-get-the-code.html#build-the-teleop-and-simulation-container): I built the teleop and simulation container.
  - [Get the Models](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/06-get-the-code.html#get-the-models): I downloaded the four models from Hugging Face.
- What I learned: Admittedly, not much today since it was mostly just running commands. I suppose I did "learn" that apparently there are four models, not just one. I'm not sure why yet, maybe they're slightly different approaches to the same task.
- What's next: I will need to [Build the Real Robot and Inference Server](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/06-get-the-code.html#build-the-real-robot-and-inference-server), which apparently can take up to an hour to complete. It says I technically don't need it until later modules, but I'd like to just follow the course sequentially whenever possible to keep things simple. After that it looks like I will be calibrating the arm.

### 2026-08-02

- What I did:
  - [Build the Real Robot and Inference Server](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/06-get-the-code.html#build-the-real-robot-and-inference-server): I built the real robot and inference server. This was tricky for two reasons:
    - I encountered an error when running

      ```bash
      ./docker/real/build.sh blackwell
      ```

      similar to the one mentioned in [this issue](https://github.com/isaac-sim/Sim-to-Real-SO-101-Workshop/issues/4), due to this line in `Dockerfile.blackwell`:

      ```dockerfile
      RUN python3 -m pip uninstall -y torch torchvision torchaudio && python3 -m pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu130
      ```

      I believe it's because flash-attention has `-std=c++17` in its [setup.py](https://github.com/Dao-AILab/flash-attention/blob/c46b8144f2d5039d3d3de05da1b668325130bb35/setup.py#L314), but [PyTorch 2.12.0+ requires C++20](https://github.com/pytorch/pytorch/pull/178662). So pinning it to 2.11.0 is a workaround for now.

    - WSL was crashing from this line in `Dockerfile.blackwell`:
      ```dockerfile
      RUN export MAX_JOBS=2 && python3 -m pip install flash-attn --no-build-isolation --no-cache-dir
      ```
      likely due to insufficient memory since apparently the compilation of flash-attn is extremely memory-hungry. So I just used a prebuilt wheel from [mjun0812/flash-attention-prebuild-wheels](https://github.com/mjun0812/flash-attention-prebuild-wheels) matching torch 2.11.0 + cu130 + Python 3.10, instead of having to compile it myself. I replaced that line with:
      ```dockerfile
      RUN python3 -m pip install https://github.com/mjun0812/flash-attention-prebuild-wheels/releases/download/v0.9.4/flash_attn-2.8.3+cu130torch2.11-cp310-cp310-linux_x86_64.whl
      ```

  - [Powering On the Robot](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/07-calibrating-so101.html#powering-on-the-robot): I unpacked all of the cables and powered on the leader/follower robots.
  - [Run the Docker Container for This Course](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/07-calibrating-so101.html#run-the-docker-container-for-this-course): I ran the Docker container, however I had to make some modifications to the provided command because I needed to manually pass in my USB ports due to issues with WSL detecting devices.
  - [Identify the Teleop Arm Port](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/07-calibrating-so101.html#identify-the-teleop-arm-port): I was unable to detect the USB ports using the
    ```bash
    lerobot-find-port
    ```
    command due to running everything in WSL. After some research, I figured out I could use a tool called [usbipd-win](https://github.com/dorssel/usbipd-win), and running:
    ```powershell
    usbipd attach --wsl --busid=<BUSID>
    ```
    in PowerShell made the devices visible to WSL.
  - [Identify the Robot Arm Port](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/07-calibrating-so101.html#identify-the-robot-arm-port): See the above bullet.
  - [Calibration Process](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/07-calibrating-so101.html#calibration-process): I calibrated the leader/follower arms.
  - [Check Your Work](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/07-calibrating-so101.html#check-your-work): I ran
    ```bash
    python docker/real/scripts/so101_check_calibration.py
    ```
    to check that my calibration was correct. Apparently most of the joints had significant deviations from the means of the calibration dataset and most of them said "⚠ WARN" instead of "✓ PASS". Not sure why this was the case because I definitely moved the joints to their absolute limits. Maybe it's just due to some variations in the print model/quality or motors. However, the section does mention "A warning is advisory and does not necessarily mean the calibration is incorrect", so it's most likely fine.
  - [Teleoperation](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/08-operating-so101.html#teleoperation): I was able to teleoperate the robot using the leader arm. This was pretty fun, and admittedly I did practice picking up vials for a bit. It has some quirks and the joints can feel a bit stiff at times, but it's mostly very intuitive to operate.

- What I learned:
  - I may need to invest in additional RAM at some point due to being unable to compile flash-attention on my own machine.
  - Using USB devices with WSL is tricky but possible. I'm hoping this doesn't cause issues with the cameras later.
  - Teleoperating the robot is fairly intuitive.
- What's next: [Camera Setup](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/08-operating-so101.html#camera-setup): I need to set up the wrist-mounted camera and webcam. I'm hoping WSL does not cause major issues with this.

### 2026-08-03

- What I did:
  - I moved the arms from my desk to the workspace.
  - I bought a USB extension cable to reach the arms/cameras in the workspace from my computer.
  - I recalibrated the arms in the workspace and tested picking up some vials.
  - [Camera Setup](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/08-operating-so101.html#camera-setup):
    - I attached the wrist-mounted camera to the follower arm.
    - I attempted to detect the camera in WSL using the
      ```bash
      lerobot-find-cameras opencv
      ```
      command after running
      ```powershell
      usbipd attach --wsl --busid=<BUSID>
      ```
      but was unable to. I will need to investigate this further tomorrow.
- What I learned: As I feared, there may be issues with WSL detecting cameras. The process that worked for detecting the arm USB ports unfortunately did not work for the wrist-mounted camera. I will need to investigate this further.
- What's next: Hopefully I will find a way to detect the wrist-mounted camera and webcam in WSL. Then, the next step is to [Run Teleoperation With Cameras](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/08-operating-so101.html#run-teleoperation-with-cameras).

### 2026-08-04

- What I did:
  - I spent some time trying to get the wrist-mounted camera detected in WSL. Apparently WSL doesn't support USB webcams by default, so I built a custom kernel (with a lot of help from Claude) to fix that.
  - I was able to detect `/dev/video0` in WSL, but hit a new problem: frames come through corrupted, seemingly because streaming video over `usbip` just isn't reliable.
- What I learned: Getting USB cameras to work in WSL is very tricky. I will once again need to do more research.
- What's next: I'm going to try capturing the camera on the Windows side and stream the frames into WSL, apparently that might work. Or maybe I'll find an issue somewhere that mentions a solution.

### 2026-08-05

- What I did:
  - I decided to just install Ubuntu on a separate drive instead of trying to make WSL work. There have been too many workarounds, and I'm afraid things will only get more difficult.
  - I ordered a [2TB SSD](https://a.co/d/0erEIk2Q) to install and boot Ubuntu on. I realize this is likely overkill just for Ubuntu, but I may want the extra storage space in the future for datasets, AI models, etc.
  - I ordered a [128GB flash drive](https://a.co/d/020EsMnX). Yes, also overkill, but it might be useful.
  - I read the [Install Ubuntu Desktop](https://ubuntu.com/desktop/docs/en/latest/tutorial/install-ubuntu-desktop/#install-ubuntu-desktop) tutorial.
- What I learned: Installing Ubuntu is probably not as scary as I'd initially thought. I probably should have done this initially since I was hearing about the difficulties people were having with running the SO-ARM101 and/or cameras with WSL, and early in the course it explicitly mentions in the [Computer Hardware Prerequisites](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/02-how-to-take-this-course.html#computer-hardware-prerequisites) section that they tested the workshop on Ubuntu Linux 24.04, with no mention of other operating systems.
- What's next: I should receive the SSD and flash drive tomorrow. I'll have to open my case to install the SSD but it should be quick. Installing Ubuntu shouldn't be too painful, and then I will have to repeat most of the course to get to where I left off, but I'm already familiar with the process. Hopefully then the cameras will work!

### 2026-08-06

- What I did:
  - I installed the SSD in my computer.
  - I downloaded the Ubuntu image to my flash drive.
  - I installed Ubuntu on my new SSD.
  - I played around with Ubuntu for a bit and installed some basic apps like Chrome and Visual Studio Code.
- What I learned: Installing Ubuntu was pretty easy. It will take some getting used to since the UI, shortcuts, navigating tabs, etc. are very different from Windows.
- What's next: I will need to repeat the [Get the Code and Models](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/06-get-the-code.html#get-the-code-and-models) section of the course now that I'm on Ubuntu, starting with [Build the Teleop and Simulation Container](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/06-get-the-code.html#build-the-teleop-and-simulation-container).

### 2026-08-07

- What I did:
  - [Build the Teleop and Simulation Container](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/06-get-the-code.html#build-the-teleop-and-simulation-container): I built the teleop and simulation container (again) on Ubuntu.
  - [Build the Real Robot and Inference Server](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/06-get-the-code.html#build-the-real-robot-and-inference-server): I built the real robot and inference server (again) on Ubuntu. 
  - [Get the Models](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/06-get-the-code.html#get-the-models): I downloaded the four models from Hugging Face (again) on Ubuntu.
  - I recalibrated and tested the arms.
- What I learned: It's much easier to follow the course when the default commands work, like `lerobot-find-port`, instead of finding workarounds due to WSL quirks.
- What's next: Hopefully now I can get the cameras to work and continue where I left off!

### 2026-08-08

- What I did:
  - [Camera Setup](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/08-operating-so101.html#camera-setup): I was finally able to detect the cameras!
  - [Run Teleoperation With Cameras](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/08-operating-so101.html#run-teleoperation-with-cameras): I ran teleoperation with the wrist-mounted camera and webcam. 
- What I learned: I can see why this might be a tricky task for a model to learn, and why it's probably necessary to have a second external camera, because the wrist-mounted camera only provides a very narrow view of what the arm happens to be currently pointed at.
- What's next: [Sim-to-Real Strategy 1: Domain Randomization](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/09-strategy1-dr-teleop.html#sim-to-real-strategy-1-domain-randomization): It looks like I will be teleoperating the arm in simulation with Isaac Lab, which should be very interesting!

### 2026-08-09

- What I did:
  - I was getting a seg fault when starting Isaac Sim. Apparently it was an issue with the GPU driver so I downgraded that and it worked.
  - I was missing assets for the simulation because the asset files were just Git LFS pointer files, not the real data. I pulled the actual files from the repo and was able to launch the simulation.
  - [Practice Teleoperation in Simulation](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/09-strategy1-dr-teleop.html#practice-teleoperation-in-simulation): I was able to teleoperate the arm in the Isaac Sim simulation which was a very interesting and somewhat strange experience. There are some quirks with the physics and such and the environment had a weird sort of uncanny familiarity to it.
- What I learned: Teleoperating the robot in simulation unfortunately does not feel like a vritual exact replica of the real thing, and there are some subtle but noticable quirks with friction, collisions, gravity, etc.
- What's next: [Start Recording Demonstrations](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/09-strategy1-dr-teleop.html#start-recording-demonstrations): The next step will be to actually start recording dataset examples in the simulation.

### 2026-08-10

- What I did: [Recording Demonstrations](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/09-strategy1-dr-teleop.html#recording-demonstrations): I recorded my first 5 demonstrations in simulation. I had to stop there because Isaac Sim would crash, but only and consistently after trying to save the second recording in that session. I think it might be related to a "Svt[warn]: Failed to set thread priority: Invalid argument" error I was getting after the episode gets copied to the CPU to be processed and saved.
- What I learned: Recording demonstrations is actually surprisingly hard, but it seems like I'm rapidly improving.
- What's next: I will need to investigate the crashing issue since setting up Isaac Sim for every recording is very time-consuming, and apparently I should aim for at least 70 of them.

### 2026-08-11

- What I did: I discovered that the issue from yesterday that was causing Isaac Sim to crash was actually a memory issue, not anything related to the "Svt[warn]: Failed to set thread priority: Invalid argument" warning. After saving an episode, it seems like they accumulate in memory for some reason. Attempting to save a second episode was using up all of my memory, so Isaac Sim was being killed. I added a 16GB swapfile as a workaround and successfully recorded ~6 demonstrations in a row with no crashes.
- What I learned: Once again, I have more evidence that maybe I need to invest in more RAM.
- What's next: I think now I can actually (hopefully) start recording a meaningful number of demonstrations without interruptions.

### 2026-08-12

- What I did: I started a new dataset from scratch because the previous one was cluttered with tests from when I was debugging the crashing issue, and I only had 12 recordings anyway. Today I recorded 10 high quality demonstrations in a row without a single crash.
- What I learned: I'm getting a bit better at racking vials smoothly and efficiently.
- What's next: I will need to continue recording demonstrations until I reach at least 70, or ideally maybe more like 100. I'll probably try to do at least 10-20 per day.

### 2026-08-13

- What I did: I just recorded 10 more demonstrations today. I'm at 20 now.
- What I learned: Not really much today besides improving slightly at operating the arm, if that counts.
- What's next: I will need to continue recording demonstrations until I reach at least 70, or ideally maybe more like 100. I'll probably try to do at least 10-20 per day.

### 2026-08-14

- What I did: I just recorded 30 more demonstrations today. I'm at 50 now.
- What I learned: Not really much today besides improving slightly at operating the arm, if that counts.
- What's next: I will need to continue recording demonstrations until I reach at least 70, or ideally maybe more like 100. I'll probably try to do at least 10-20 per day.

### 2026-08-15

- What I did:
  - I recorded another 50 demonstrations today. I'm at 100 now. I think that should be enough.
  - I read the remainder of the [Sim-to-Real Strategy 1: Domain Randomization](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/09-strategy1-dr-teleop.html#sim-to-real-strategy-1-domain-randomization) section.
- What I learned: I learned more about domain randomization and what specific conditions are randomized between resets of the simulation.
- What's next: Next is the [Isaac GR00T: Vision-Language-Action Models](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/10-groot.html#isaac-gr00t-vision-language-action-models) section, which should be very interesting!

### 2026-08-16

- What I did: I read through the [Isaac GR00T: Vision-Language-Action Models](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/10-groot.html#isaac-gr00t-vision-language-action-models) page.
- What I learned: I learned about GR00T and how to post-train it on a dataset.
- What's next: I will likely try to complete the [Hands-On: Run GR00T Post-Training Yourself](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/10-groot.html#hands-on-run-gr00t-post-training-yourself) section rather than just using the provided fine-tuned models. I think it should be an interesting learning experience.

### 2026-08-17

- What I did: I attempted the [Hands-On: Run GR00T Post-Training Yourself](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/10-groot.html#hands-on-run-gr00t-post-training-yourself) section, but the script that ran on the Brev instance failed. I think I found a workaround, but I will need to attempt the fine-tuning tomorrow when I have more time.
- What I learned: Brev is cool. I have used cloud GPU instances in the past like Lambda and Runpod, but it seems like Brev's "Launchables" are more like pre-configured projects that makes the setup a lot faster/easier than just using a generic empty machine.
- What's next: Hopefully I will figure out the fine-tuning tomorrow.

### 2026-08-18

- What I did: I was able to start fine-tuning GR00T on the Brev instance, however I had to stop it at ~20% progress because it's going to take another 2+ hours to complete, and I'm out of time tonight. Unfortunately, for some reason a checkpoint was not saved, so I will have to restart it in the morning. Brev preserves all files on the instance when it's stopped though, so it should be fairly quick to get started tomorrow morning.
- What I learned: Time management and checkpoints are important for training models.
- What's next: Hopefully I will finally be able to fine-tune GR00T on my dataset. After that is the [Sim Evaluation](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/11-sim-evaluation.html#sim-evaluation) section.

### 2026-08-19

- What I did: I successfully fine-tuned GR00T on my dataset of recordings on the Brev instance and then uploaded the model to a [Hugging Face repo](https://huggingface.co/Hawkinski/grootn16-finetune_Hawkinski_SOARM-101/tree/main). It took much longer than expected so I'm glad I started it early today.
- What I learned: Training/fine-tuning GR00T takes a very long time, even for an H100.
- What's next: Tomorrow I will start the [Sim Evaluation](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/11-sim-evaluation.html#sim-evaluation) section.

### 2026-08-20

- What I did: I completed the [Sim Evaluation](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/11-sim-evaluation.html#sim-evaluation) section. It was pretty interesting seeing the model I trained replicating the movements I recorded during the demonstrations, however the policy was not able to put a single vial in the rack, though it was able to pick one up a few times. It usually just gets close to the vials like it's thinking about picking one up but rarely actually does.
- What I learned: It's very interesting how, despite only training on 100 examples, the model has clearly learned about the "putting vials in the rack" task. It was clearly moving towards them and opening the gripper very similar to the way I did during the demonstrations.
- What's next: I'm curious why my policy is struggling to even put a single vial in the rack. I think I'll try using the provided `aravindhs-NV/grootn16-finetune_sreetz-so101_teleop_vials_rack_left` model just to see if the performance is noticably different.

### 2026-08-21

- What I did: I tested the [Sim Evaluation](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/11-sim-evaluation.html#sim-evaluation) section again, but this time I tried the provided `aravindhs-NV/grootn16-finetune_sreetz-so101_teleop_vials_rack_left` model. It actually performed significantly better than my model, despite only being trained on 75 demonstrations instead of my 100. It was only able to put a single vial in the rack in the time that I was watching it, however it was much more capable of actually picking up the vials, which my model seriously struggled with for some reason. I can only imagine I must have been a bit too fast during the demonstrations, and maybe moving more slowly and deliberately would have resulted in better performance.
- What I learned: If the difference in model performance is due to the dataset I trained mine on, then I think it must have something to do with how quickly I was moving the arm during my demonstrations. In theory, this seems like plausible explanation for the discrepancy, because I can imagine that maybe the model's actual inference time in practice is not capable of keeping up with fast, aggressive movements during the demonstrations, which may be why the arm seems to freeze up and almost get confused before picking up a vial when running my model.
- What's next: I'm considering extending my dataset or even creating a new one with some slower, more deliberate demonstrations, in hopes of seeing better performance when running the model trained on it.

### 2026-08-22

- What I did: I completed the [Real Evaluation](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/12-real-evaluation.html#real-evaluation) section. As expected, this was very interesting to watch, however the sim-to-real gap is definitely very real. For some reason, the real arm had very choppy, almost "pulsating" movements. I'm not sure what could be causing this. What's even more interesting is when switching from my model to the provided `aravindhs-NV/grootn16-finetune_sreetz-so101_teleop_vials_rack_left` model, it did perform a bit better, but still had that choppy movement, so I'm thinking it's something related to the actual arm, cameras, or workspace itself, rather than the model. The arm was unable to pick up a vial on its own, however with some minor "assistance", I was able to get it to actually rack a vial, which was very exciting to watch.
- What I learned: It seems that the sim-to-real gap is very real, and can result in some weird, unexpected behavior. However, I can tell that the model is definitely still working. It's clearly attempting to replicate what it learned from the simulated demonstrations on the real arm. I helped the arm out by putting a vial in its gripper, and shortly after it cleanly placed it in the rack with surprising grace. This makes me think that the sim-to-real gap may exist, however it may not be as hopelessly wide as one might expect.
- What's next: The next section is [Sim-to-Real Strategy 2: Co-Training With Real Data](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/13-strategy2-cotraining.html#sim-to-real-strategy-2-co-training-with-real-data).

### 2026-08-23

- What I did: I just read through the [Sim-to-Real Strategy 2: Co-Training With Real Data](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/13-strategy2-cotraining.html#sim-to-real-strategy-2-co-training-with-real-data) section today.
- What I learned: Co-training is an interesting strategy, and I was actually thinking something exactly like this might help reduce the sim-to-real gap and could improve the weird choppy movement. It seems sort of like just another form of fine-tuning, where the "base" model trained on demonstrations in simulation is being fine-tuned on real life demonstrations to try to close the gap.
- What's next: Tomorrow I will actually complete the [Sim-to-Real Strategy 2: Co-Training With Real Data](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/13-strategy2-cotraining.html#sim-to-real-strategy-2-co-training-with-real-data) section.

### 2026-08-24

- What I did: I completed the [Sim-to-Real Strategy 2: Co-Training With Real Data](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/13-strategy2-cotraining.html#sim-to-real-strategy-2-co-training-with-real-data) section.
- What I learned: I was skeptical that combining just 5 real demonstrations with the simulated ones and training on that would do anything noticable, but it seemed like the `aravindhs-NV/grootn16-finetune_sreetz-so101_teleop_vials_rack_left_sim_and_real` model was running much more smoothly than the original, which was trained on only simulated demonstrations. The arm appeared to be much more determined to get the vials into the rack this time, however its actual success rate at this was still not very good.
- What's next: Tomorrow I will start the [Sim-to-Real Strategy 3: Augmenting Datasets With Cosmos](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/14-strategy3-cosmos.html) section.

### 2026-08-25

- What I did: I just read the [Sim-to-Real Strategy 3: Augmenting Datasets With Cosmos](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/14-strategy3-cosmos.html) section because I was a bit short on time today.
- What I learned: I figured we would be generating or augmenting data in some way instead of just manually performing all of the demonstrations. Cosmos seems super interesting. Apparently it's a "world foundation model", so I wonder if it's similar at all to "JEPA" which I've also heard is a world model, and which Yann LeCun has made some interesting claims about.
- What's next: Tomorrow I will actually complete the [Sim-to-Real Strategy 3: Augmenting Datasets With Cosmos](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/14-strategy3-cosmos.html) section.

### 2026-08-26

- What I did: I tried the first model (`aravindhs-NV/so100-orig-groot-vials-rack-left-cosmos-70`) in the [Sim-to-Real Strategy 3: Augmenting Datasets With Cosmos](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/14-strategy3-cosmos.html) section.
- What I learned: The `aravindhs-NV/so100-orig-groot-vials-rack-left-cosmos-70` model did not perform as well as I'd hoped. The arm consistently gets stuck when trying to pick up a vial and just sort of rests its gripper on the mat and gives up. Maybe the nearly 1:1 ratio of 75 sim episodes + 70 Cosmos-augmented episodes is the problem, specifically the number of Cosmos-augmented episodes may be excessive.
- What's next: I'll try the other `aravindhs-NV/sreetz-so101_teleop_vials_rack_left_augment_02` model tomorrow, which was only trained on 7 Cosmos-augmented episodes. Maybe the augmented episodes can help in smaller amounts but they can become detrimental if they start to overpower the actual sim or real recordings.

### 2026-08-27

- What I did: I tried the other (`aravindhs-NV/sreetz-so101_teleop_vials_rack_left_augment_02`) model in the [Sim-to-Real Strategy 3: Augmenting Datasets With Cosmos](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/14-strategy3-cosmos.html) section today.
- What I learned: The `aravindhs-NV/sreetz-so101_teleop_vials_rack_left_augment_02` model did not perform noticably better than the other model. I'm wondering if maybe this is just a typical sim-to-real gap, and maybe I should try actually training on some demonstrations in my actual workspace.
- What's next: I'll continue with the course and start the [Sim-to-Real Strategy 4: Measuring and Closing the Gap With SAGE + GapONet](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/15-strategy4-sage.html#sim-to-real-strategy-4-measuring-and-closing-the-gap-with-sage-gaponet) section, however I will likely return to some of these previous sections to see how I could possibly modify things to improve the performance.

### 2026-08-28

- What I did: I read through the [Sim-to-Real Strategy 4: Measuring and Closing the Gap With SAGE + GapONet](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/15-strategy4-sage.html#sim-to-real-strategy-4-measuring-and-closing-the-gap-with-sage-gaponet) section today.
- What I learned: SAGE and GapONet are super interesting. I figured there must be a more elegant way to close the sim-to-real gap than just trial and error. It's funny to me that training a neural net like GapONet can help solve problems related to the training of other neural nets. I think they may potentially be useful for improving some of the issues I've had with my arm's performance. 
- What's next: Tomorrow I will look into SAGE and GapONet further.

### 2026-08-29

- What I did: I completed the [Run Simulation Data Collection](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/15-strategy4-sage.html#run-simulation-data-collection) step in the [Sim-to-Real Strategy 4: Measuring and Closing the Gap With SAGE + GapONet](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/15-strategy4-sage.html#sim-to-real-strategy-4-measuring-and-closing-the-gap-with-sage-gaponet) section today. The arm just sort of scraped its gripper along the ground in Isaac Sim which was a bit odd.
- What I learned: I'll need to actually complete the [Run Real Robot Data Collection](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/15-strategy4-sage.html#run-real-robot-data-collection) step tomorrow, but if I understand correctly, the robot will do what it just did in the simulation in real life and the error or deviation between the joint positions, velocities, and torques will be measured.
- What's next: Tomorrow I'll complete the [Run Real Robot Data Collection](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/15-strategy4-sage.html#run-real-robot-data-collection) step.

### 2026-08-30

- What I did: I completed the [Run Real Robot Data Collection](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/15-strategy4-sage.html#run-real-robot-data-collection) step in the [Sim-to-Real Strategy 4: Measuring and Closing the Gap With SAGE + GapONet](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/15-strategy4-sage.html#sim-to-real-strategy-4-measuring-and-closing-the-gap-with-sage-gaponet) section today. I had the arm perform the same "pick_place" motion in real life where, as expected, the arm sort of just scraped its gripper along the floor of the workspace.
- What I learned: There are definitely some significant deviations between the sim and real data judging by the plots generated for the pick_place motion. The position plots are generally fairly close or even almost exactly the same between sim and real, however the velocity and torque plots are extremely far off at times.
- What's next: It looks like GapONet may not be integrated with GR00T and the SO-101 yet, however it seems very promising for closing this sim-to-real gap. Tomorrow I may look into it in more detail and see how feasible it might be to try integrating it.

### 2026-08-31

- What I did: I just did some brief investigation into the [GapONet](https://github.com/jiemingcui/gaponet) repository today.
- What I learned: While it seems like GapONet is mainly designed for humanoid robots at the moment, the course explicity mentions and shows an example of how it was used for the SO-101, so there is definitley a way to get it working.
- What's next: I'll need to read through the SAGE/GapONet repositories more thoroughly.

### 2026-09-01

- What I did: I just did some more reading of the [GapONet](https://github.com/jiemingcui/gaponet) repository today.
- What I learned: If I understand correctly, GapONet uses my sim and real SAGE outputs for specific motions with its RL model. I think a small issue is that the sim and real outputs were sampled at different frequencies (50Hz for real and 200Hz for sim). I might be able to just modify the command provided in the course for the [Run Simulation Data Collection](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/15-strategy4-sage.html#run-simulation-data-collection) section and repeat the data collection at the correct frequency.
- What's next: I'll try modifying that command and repeating the sim data collection tomorrow.

### 2026-09-02

- What I did: I went through the [Installation](https://github.com/jiemingcui/gaponet#installation) steps for [GapONet](https://github.com/jiemingcui/gaponet) today.
- What I learned: I may have been mistaken about needing both the real and sim motion data, so the different sampling rates may not be an issue. According to the [Motion Data](https://github.com/jiemingcui/gaponet#motion-data) section of the README, the expected format for the motion data only appears to contain keys for real data.
- What's next: I'll start working through the [Adding a New Robot](https://github.com/jiemingcui/gaponet#adding-a-new-robot) section of the README tomorrow to see if I can use the SO-101 with GapONet.

### 2026-09-03

- What I did: I started adding the files/folders mentioned in the [Adding a New Robot](https://github.com/jiemingcui/gaponet#adding-a-new-robot) section of the GapONet README for the SO-101.
- What I learned: I'm realizing adapting the GapONet repository to work with the SO-101 is a pretty significant task, but I think it's possible.
- What's next: I'll continue adapting the files/code for the SO-101. This will likely require extensive reading and comparing of the existing code/files of the repository to understand how everything is supposed to fit together.

### 2026-09-04

- What I did: I continued modifying the files I copied in GapONet to work with the SO-101, like `gaponet/source/sim2real/sim2real/tasks/so_101/__init__.py`, and parts of `gaponet/source/sim2real/sim2real/tasks/so_101/so_101_env.py` and `gaponet/source/sim2real/sim2real/tasks/so_101/so_101_env_cfg.py`.
- What I learned: Some of the files I'm supposed to modify according to the [Adding a New Robot](https://github.com/jiemingcui/gaponet#adding-a-new-robot) section of the README look pretty scary. Like, for example, `gaponet/source/sim2real/sim2real/tasks/so_101/so_101_env.py`, which is currently 1,033 lines long. I'm hoping much of this is either redundant for the SO-101 or does not depend on a specific robot and can be left alone.
- What's next: I'll continue adapting the files/code for the SO-101.

### 2026-09-05

- What I did:
  - I continued modifying the files I copied in GapONet to work with the SO-101.
  - I added a `csv_to_gaponet_npz.py` script to convert SAGE motion outputs for the "pick_place" motion to the `.npz` format that GapONet expects.
  - I was able to perform 50 training iterations on the CPU with `--num_envs=256`, and the model appeared to be converging.
- What I learned: Adapting the code to work with the SO-101 took some time and a lot of AI assistance, but it wasn't as bad as expected. However, I had to run the training on the CPU because of an issue with the default version of Isaac Sim not being compatible with my GPU (5070 TI).
- What's next: I will see if I can upgrade to a newer version of Isaac Sim so I can run the training on the GPU.

### 2026-09-06

- What I did: I collected recordings for all 50 of the so101 motions in the SAGE repo to use as train/test data with GapONet.
- What I learned: I decided to just skip trying to upgrade Isaac Sim because apparently it will be quite a significant refactor since there are breaking API changes. I'll just try training the GapONet model on the CPU for now and see if that's feasible.
- What's next: Now that I've collected data for the 50 motions, I will attempt a serious GapONet training run tomorrow.

### 2026-09-07

- What I did:
  - I trained the GapONet MLP model for 2,000 steps on a train split of data from 40 (80%) of the SAGE motions I recorded yesterday.
  - I ran `play.py` on the test split of data from the remaining 10 (20%) of the SAGE motions. I first tested the untrained `model_0.pt` checkpoint to get a baseline to compare to. It got the following error values for each of the 6 joints (lower is better):

    | Rotation | Pitch | Elbow | Wrist_Pitch | Wrist_Roll | Jaw
    | --- | --- | --- | --- | --- | --- |
    | 297.1616 | 248.1729 | 259.5990 | 244.6589 | 389.6175 | 140.4636

    I then tested it again but on the final `model_1999.pt` checkpoint to see if the model actually learned to generalize to new motions during training, and got the following results:

    | Rotation | Pitch | Elbow | Wrist_Pitch | Wrist_Roll | Jaw
    | --- | --- | --- | --- | --- | --- |
    | 246.3926 | 213.1960 | 210.8976 | 125.2883 | 65.9685 | 47.3049

- What I learned: The model definitely learned to generalize to new motions during training judging by the error values for certain joints being significantly lower for the `model_1999.pt` checkpoint compared to the untrained `model_0.pt` checkpoint. In theory, this means it should be able to compensate somewhat for the sim-to-real gap. I'm not sure how meaningful these results are, however, since some of the error differences for certain joints were not as significant even after 2,000 steps of training. 

- What's next: The next step is to test if the trained GapONet model actually meaningfully narrows the sim-to-real gap when used with the actual arm. I can either use the model in the simulation environment when collecting demonstrations so the simulated arm's movement better matches the real arm's movement, or I can use the model on the real arm during inference time so actions are corrected before execution. I'll probably try GapONet on the real arm first since this does not require collecting an entire dataset and fine-tuning GR00T again.

### 2026-09-08

- What I did: I tried a script that corrects actions in `so101_eval.py` using the exported GapONet `policy.pt` model.
- What I learned: The arm flails wildly when its actions are corrected by the GapONet model. I'm not sure if this is an issue with the script or the model itself. Interestingly, when viewing the joint positions in rerun (with the real arm disabled of course), all 6 joints seem to oscillate together rapidly in a synchronized manner, which is very bizarre. This could be a bug in the script, or the model may have "learned" a strange shortcut for minimizing the error.
- What's next: I'll need to debug this issue tomorrow. I think I might try different checkpoints to see if the behavior differs, which would indicate that this may be a model/training issue.

### 2026-09-09

- What I did: I made some interesting findings today involving the weird synchronized oscillating behavior. First, if the workspace light is turned off, the oscillating sawtooth patterns on the joint positions in rerun disappear almost immediately, and the joint positions become very calm and flat. Shortly after turning the light on they become choppy again. Second, and perhaps more importantly, I had not noticed that this sawtooth pattern actually appears on the joint positions even with the GapONet correction disabled, however it's more subtle. This means it's a fundamental issue with GR00T itself, and GapONet may just be amplifying this for some reason. This is likely related to the choppy movement I noticed in the arm starting back on 08-22. 
- What I learned: GapONet may not be the issue at all. I will need to investigate the GR00T model further.
- What's next: I may try different GR00T checkpoints tomorrow to try to narrow down what, if anything, seems to be correlated with the choppy movement, assuming for now this is a GR00T/model issue.

### 2026-09-10

- What I did: I did some more experiments to narrow down the source of the choppy joint plots. 
- What I learned: My own fine-tuned GR00T checkpoint appears to cause the same sawtooth pattern, however it was trained in the same simulation as the `aravindhs-NV/grootn16-finetune_sreetz-so101_teleop_vials_rack_left` model, so they should be fairly similar. I tried moving the arm closer to my computer so I could skip the USB extension cable and connect the arm/cameras directly, and I also tried a different USB hub for the arm and camera cables. This had no noticable effect, which rules out a cable issue. Considering the waves in the rerun joint plots seemed to increase in frequency when a light is shined on the cameras, I'm thinking this is an issue with the lighting in my real environment not resembling the lighting in the simulated demonstrations GR00T was fine-tuned on.
- What's next: I think I'll try the "co-trained" `aravindhs-NV/grootn16-finetune_sreetz-so101_teleop_vials_rack_left_sim_and_real` model from the [Sim-to-Real Strategy 2: Co-Training With Real Data](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/13-strategy2-cotraining.html#sim-to-real-strategy-2-co-training-with-real-data) section tomorrow. I'm curious to see if the inclusion of real demonstrations in the dataset GR00T was fine-tuned on will have any effect on the choppy joint plots. If it does, that would indicate that this may be a sim-to-real gap between the lighting in the simulation and the lighting in my actual workspace, despite the domain randomization.

### 2026-09-11

- What I did: I (probably) found the source of the choppy joint plots today.
- What I learned: I tested the co-trained `aravindhs-NV/grootn16-finetune_sreetz-so101_teleop_vials_rack_left_sim_and_real` model and it didn't have a noticable effect on the joint plots. I added a print statement to measure the duration of `actions = policy.get_action(obs)`, and just by observing the rate of the print statements themselves (not the duration values), I noticed the frequency of the loop was not only perfectly synchronized with the waves in the joint plots, but it was proportional to the brightness of the workspace. According to Claude, some cameras have `auto_exposure` enabled by default. Apparently this can cause variable camera capture latency depending on the brightness, which is what caused a difference in frequency of the plots and eval loop depending on the brightness, so I modified the code to use a fixed manual exposure value. This was not the main issue causing the choppy joint plots, however. That turned out to be (probably) an issue related to the `action_horizon`, specifically the "action-chunking seam" according to Claude. It suggested using a "temporal ensembling" approach. It seems to have improved the performance, and the joint plots seem much smoother. After some tuning of the parameters, I was able to observe what was probably some of the best arm behavior so far. It was often able to pick up a vial, and it usually got reasonably close to placing it in the rack. At times it would even go back for a second vial, which is something I don't think I saw previously. It's clear that the actual inference/eval code itself seems to have been a major bottleneck, which is a bit ironic. I even tested GapONet and it flailed noticably less, however its behavior was still pretty much nonsensical. I will have to investigate that further.
- What's next: I'll look into this temporal ensembling approach in more detail tomorrow. Claude also suggested just lowering the `action_horizon` value, so maybe that would be worth testing as well instead of using an entirely new approach. I'll also try experimenting with the parameters some more to see if I can improve the performance any further.

### 2026-09-12

- What I did: I just experimented with different `query_stride` and `ensemble_decay` values in the modified temporal ensembling `so101_eval.py`.
- What I learned: It seems like none of the values result in particularly impressive behavior, despite the improvement I noticed yesterday. I'm now thinking the fine-tuned GR00T model itself might be the next place to look.
- What's next: I'm thinking of collecting some real demonstrations in my actual workspace and fine-tuning GR00T on those, instead of just using the co-trained checkpoint provided with the course. Maybe actually fine-tuning on my workspace specifically will improve the performance.

### 2026-09-13

- What I did: I followed the [(Optional) Collecting Real Demonstrations With LeRobot](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/13-strategy2-cotraining.html#optional-collecting-real-demonstrations-with-lerobot) instructions in the [Sim-to-Real Strategy 2: Co-Training With Real Data](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/13-strategy2-cotraining.html#sim-to-real-strategy-2-co-training-with-real-data) section today to record some real demonstrations in my actual workspace.
- What I learned: I was able to record 4 demonstrations, however I was getting some strange issues with saving the dataset. I'll have to investigate this further tomorrow.
- What's next: I'll try to figure out why I'm having issues saving the recordings tomorrow.

### 2026-09-14

- What I did: I recorded 15 episodes of real demonstrations today.
- What I learned: I technically had no issues with saving the episodes and I can see that 15 were saved to the dataset folder, however I did notice a warning that I saw yesterday. I think yesterday I assumed this meant the saving failed, but the episodes may have been saved after all. I believe it's an error that's caused by ending the batch of recordings when the gripper is closed. For some reason the gripper servo throws an "overload error", and I can see its LED has turned red. The fix seems to be as simple as ending each recording with the gripper slightly open.
- What's next: I think I might try to fine-tune on 20-30 real demonstrations, so I may record another 5-15 tomorrow.

### 2026-09-15

- What I did: I recorded another 15 real demonstrations today.
- What I learned: Not much today, although I did notice another issue with saving the datasets. I get an "invalid username or password" error. I think this is related to uploading the dataset to Hugging Face.
- What's next: I'll try to at least get the Brev instance set up tomorrow for fine-tuning GR00T on a mixture of real and sim demonstrations, and possibly start the training.

### 2026-09-16

- What I did: I noticed that unfortunately, for whatever reason, the 15 episodes I recorded last night did not save. I have no idea why. Today I recorded another 15 real demonstrations.
- What I learned: Not much today since I'm basically just repeating what I did yesterday.
- What's next: Now that I actually do have the full 30 real demonstrations I was aiming for, I'll try to get the Brev instance set up tomorrow for fine-tuning GR00T.

### 2026-09-17

- What I did: I tried merging my first dataset of 15 real demonstrations with the one from last night with a script that makes use of `merge_datasets` from lerobot. 
- What I learned: Unfortunately I somehow managed to overwrite the dataset from last night that I saved locally with the older one that was already uploaded to Hugging Face. It seems I've had some bad luck with completing these final 15 demonstrations recently.
- What's next: I'll probably record another 15 episodes tomorrow, and of course this time I will be very careful about saving backups.


### 2026-09-18

- What I did: I collected yet another 15 recordings today. I was more careful about saving them this time.
- What I learned: Not much today since I've become very familiar with the recording process.
- What's next: I'll merge the previous and new datasets and try to begin fine-tuning GR00T on them tomorrow.

### 2026-09-19

- What I did: I unfortunately had yet another, and hopefully the final, dataset issue. Apparently the `wrist` and `front` camera ports were swapped during the recordings. I looked into trying to just manually swap the names in the folders and `.parquet` files, but this seemed very risky and likely to introduce a critical bug. I decided to just record another 25 demonstrations with the correct camera ports set. I chose 25 instead of 30 this time because both are fairly arbitrary, however I like that 25 is a nice 1:4 ratio of real to sim demonstrations that can be merged with my 100 sim recordings. This will just be a place to start in case later I want to do other fine-tuning experiments with a different ratio.
- What I learned: Once again, not much today since I've become very familiar with the recording process. One benefit of recording a fresh dataset I noticed, however, is I don't have to worry about merging this with the other half that I recorded a few days ago. I've already uploaded the 25 recordings to the Hugging Face dataset repo, so I should be ready to start fine-tuning tomorrow (hopefully).
- What's next: Hopefully I can begin fine-tuning GR00T tomorrow.

### 2026-09-20

- What I did: I merged the 25 real examples with my previous dataset of 100 sim examples. I followed the [Hands-On: Run GR00T Post-Training Yourself](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/10-groot.html#hands-on-run-gr00t-post-training-yourself) section again to test fine-tuning GR00T on this merged "sim and real" dataset.
- What I learned: I just tested the fine-tuning for about 200 steps. The loss is noticably decreasing, so everything seems to be ready for a full fine-tuning run.
- What's next: I'll perform a full fine-tuning run of GR00T on this merged dataset tomorrow.

### 2026-09-21

- What I did: I fine-tuned GR00T for 20,000 steps on the merged dataset. I uploaded the [model](https://huggingface.co/Hawkinski/grootn16-finetune_Hawkinski_so101-vials-to-rack-sim-and-real) to Hugging Face.
- What I learned: Not much, it was mostly just watching the training and making sure nothing went wrong.
- What's next: I'll test the new model on the arm tomorrow and see how including real examples of my actual workspace and a higher real to sim ratio impacts its performance.

### 2026-09-22

- What I did: I tested the new fine-tuned GR00T model on the arm today.
- What I learned: The arm definitely performed better with the new model. I think the 25 real examples of my actual workspace helped. I also noticed the performance improves significantly when increasing the `action_horizon`.
- What's next: I'll experiment more with different values for the `action_horizon` and other parameters for the temporal ensembling code. I might also try some other checkpoints like step 15,000 or 10,000 since I only tested the 20,000 model.

### 2026-09-23

- What I did: I tested the `checkpoint-10000` checkpoint today.
- What I learned: The performance is noticably worse with the `checkpoint-10000` model compared to `checkpoint-20000`. I'm wondering now if training beyond even 20,000 steps might actually result in some additional performance gains.
- What's next: I might consider training for longer from `checkpoint-20000`, perhaps for 25,000 steps, to see if the loss continues to decrease meaningfully and if this results in noticable improvements in vial-to-rack performance.

### 2026-09-24

- What I did: I spent at least half an hour today trying but failing to connect to the Brev instance again so I can test if I can resume from `checkpoint-20000` to continue fine-tuning, probably until step 25,000.
- What I learned: I'm not sure why it hangs on "waiting for instance to be ready...". It seems both Brev and Nebius, the actual GPU provider for this instance, apparently aren't experiencing any issues or outages, at least judging by a quick search.
- What's next: Hopefully this was just some temporary issue that will be resolved by tomorrow and in that case I might just start the fine-tuning.

### 2026-09-25

- What I did: I was able to connect to the Brev instance today. I'm not sure what the issue was last night. I fine-tuned the GR00T model from `checkpoint-20000` to `checkpoint-25000` and uploaded the checkpoint to the repo.
- What I learned: It seemed like the training loss was not really decreasing very much, if at all, by fine-tuning further after step 20,000. Maybe by around steps 15,000-20,000 or so additional training provides little benefit.
- What's next: I'll test the new `checkpoint-25000` model on the arm tomorrow to see if there's any noticable difference in performance.

### 2026-09-26

- What I did: I tested the `checkpoint-25000` model on the arm today.
- What I learned: I was skeptical that training from 20,000 steps to 25,000 would do anything because the loss didn't appear to decrease as much as I'd expected. However, the new `checkpoint-25000` model performed very well. I may just be imagining it, but it seems to perform significantly better than `checkpoint-20000`, from what I remember. I may test `checkpoint-20000` again just to compare and see if there really is a noticable difference.
- What's next: I may look into GapONet again now that I've improved the GR00T model's performance to something more acceptable. I think it makes more sense now because before the GR00T model was not performing nearly as well, and "correcting" the smaller differences between the sim and real arm may have been the wrong approach, and was probably a bit premature.

### 2026-09-27

- What I did: I tested the trained GapONet MLP with `checkpoint-25000` on the arm today.
- What I learned: Even with the `checkpoint-25000` model's better performance, the GapONet MLP only seems to make things worse. The movement becomes choppy and erratic. However, it's noticably less crazy than when I tested it before on the previous fine-tuned GR00T model when it was flailing around. I was wondering if using the simpler MLP architecture for GapONet was part of the problem, since I believe DeepONet is the "intended" default model to use with it, and intuitively it seems like the transformer might perform better as well. However, I'm curious if GapONet can even close the gap between sim and real versions of even the 50 generic motions it was trained on. If it struggles with that, there may be a more fundamental issue here.
- What's next: I might look into testing GapONet on just sim and real recordings of some of the 50 generic motions it was trained on to see if it's even able to close the gap with those.

### 2026-09-28

- What I did: I investigated GapONet some more today and the possibility of using it in sim when collecting data instead of in real life at inference time. 
- What I learned: I'm becoming more convinced that using the GapONet model at inference time with the real arm may not be the ideal approach. The course even mentions "Integrate into the simulation environment" as the first of 2 options for [Using Paired Data for Gap Bridging](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/15-strategy4-sage.html#using-paired-data-for-gap-bridging) just before the GapONet section, and "Use at real-robot deployment" is the second option, and "is the idea behind the future work on GapONet + GR00T integration", implying this is a work in progress. I noticed this before, but I figured it would be worth it to at least attempt using GapONet at inference time, but maybe there's a good reason this is considered "future work".
- What's next: I may look into how to use GapONet when collecting recordings in sim.

### 2026-09-29

- What I did: I looked into how exactly I would get started using GapONet for applying corrections during sim demonstrations.
- What I learned: It seems like it may actually be possible to just reuse my 100 sim recordings to test GapONet in sim. I would essentially collect 2 datasets using the joint commands from those 100 demonstrations, however the only difference is for one of the datasets the sim arm will be corrected by GapONet. Then I fine-tune 2 separate GR00T checkpoints on these and compare them to test if GapONet is actually helping. This means I don't need to record another 100 demonstrations, and more importantly it will be a fair comparison between "no GapONet" vs. "GapONet" since both datasets will be collected from the exact same initial joint commands.
- What's next: I'll try to get started with the code to record a new dataset just from the existing joint commands from my 100 sim demonstrations tomorrow.

### 2026-09-30

- What I did: I started a script for loading the dataset of 100 sim recordings and using the joint commands to record new "no GapONet" and "GapONet" datasets to train GR00T on to test if GapOnet is effective.
- What I learned: One thing I did not consider is that to create 2 identical-looking datasets, one using GapONet and one without, I will need to disable the domain randomization that randomizes the sim environment. One downside of this is the GR00T models likely won't generalize as well, however this isn't a huge concern because the point of fine-tuning GR00T again on these 2 datasets is simply to test if GapONet is working and whether it's meaningfully effective, not to create the best possible models.
- What's next: I'll try to finish this script tomorrow so it records the 2 new sim datasets using the joint commands from my 100 sim recordings; one where the commands are corrected by my GapONet MLP, and one using only the raw joint commands.

### 2026-10-01

- What I did: I mostly finished and tested the script for loading the dataset of 100 sim recordings and using the joint commands to record new GapONet/no GapONet datasets.
- What I learned: I was able to watch the arm in Isaac Sim following the joint commands from the first of my 100 recordings. However, the movement seemed really strange. Not sure if this is a bug or if the first episode really was some sort of mistake that made it into the dataset.
- What's next: I'll try to figure out if the weird arm motion in the sim is a bug tomorrow and hopefully run the script on the entire dataset, and then repeat with GapONet enabled.

### 2026-10-02

- What I did: I continued with trying to get the script to load my sim recordings.
- What I learned: I think I identified a bug that caused the strange movement, but now the arm just sits motionless in Isaac Sim which is also very strange. I'm not sure why it's not actually following the joint commands from the recording.
- What's next: I'll figure out what's preventing the arm from following the joint commands in the sim tomorrow.

### 2026-10-03

- What I did: I was finally able to replay the joint commands from some of my 100 sim recordings in Isaac Sim.
- What I learned: I realized some fundamental issues with my idea of recording new "no GapONet" and "GapONet" datasets to train GR00T on to test if GapOnet is effective. Since the environment was randomized for every episode I recorded, the joint commands are specific to the random locations of the vials and rack for that episode. That means I can't just set a seed to keep all environments of these 2 new datasets consistent because existing joint commands will fail to actually pick up the vials, and therefore GR00T will learn nothing useful when fine-tuned on these 2 datasets, so it won't be an effective test to determine if GapONet is working. I did however test the replaying of these joint commands with and without GapONet. It seems GapONet still causes that familiar choppy, vibrating behavior, but generally the arm follows the joint commands. This may be a bug in how GapONet's correction is being applied, but I have a feeling this may really just be how the simpler MLP model performs since I saw similar behavior when using it on the real arm. Maybe I need to investigate the DeepONet and/or Transformer architectures instead. This is somewhat reassuring though, because it suggest that the GapONet MLP's poor performance on the real arm may have been more of an issue with the MLP itself than something specific about trying to use it on the real arm during inference time, so maybe there's still hope for that approach instead of using it in sim and having to record an entire new dataset. 
- What's next: I'll look into if there is a bug with how GapONet's correction is being applied tomorrow.

### 2026-10-04

- What I did: I tested the GapONet MLP again after adding a small optimization that Claude suggested for how GapONet's corrections are applied. It seems just as shaky as before.
- What I learned: I'm starting to think the MLP is working as expected and there are no serious bugs here, and also that switching to the DeepONet or Transformer architecture isn't necessarily going to result in vastly different behavior. I'm considering that the issue is simply that the 50 generic SAGE motions I recorded and trained the GapONet MLP on are just too generic for this application, and don't resemble the actual "vial to rack" task very well. I'm wondering if there may be a way to instead run the joint commands from an actual sim dataset of moving vials to the rack on the real arm, record the resulting motions, and use these to train GapONet in the same way as before, however now the motions actually closely resemble what the arm will be doing. This seems like a fairly obvious solution if possible, and maybe I should have attempted this first instead of assuming the 50 generic SAGE motions would be sufficient.
- What's next: I'll see if it's feasible to replay a sim dataset on the real arm to use the resulting sim-to-real gap to train GapONet again, instead of using the 50 generic SAGE motions.

### 2026-10-05

- What I did: I added a script to convert the joint commands from my existing 100 sim recordings to the format that SAGE expects for replaying on the real arm.
- What I learned: It was surprisingly easy to convert my existing sim dataset to the SAGE motion file format. I'll likely be able to replay my sim dataset on the real arm to record the sim-to-real gap and train GapONet again, but this time on motions that make sense for the task I'm trying to do. Maybe I should have considered doing this earlier since it seems like a fairly cheap experiment that could have significant results.
- What's next: I'll try to start replaying the 100 motion files on the real arm tomorrow.

### 2026-10-06

- What I did: I tried replaying the first of my 100 converted motion files on the arm using the SAGE script.
- What I learned: I was getting an error about the arm's gripper motor that was causing the script to crash. I'm not sure if this is an issue with the conversion script I ran last night, the actual sim data itself, or something else, although I do remember encountering a similar error previously. 
- What's next: I'll try to fix this motor error tomorrow.

### 2026-10-07

- What I did: I tried to resolve the overload error coming from the gripper motor today with no luck.
- What I learned: I compared the joint commands converted from my motion files to the ones from the generic 50 SAGE motions and they seem reasonable. I did notice that a red LED flashes on the arm's gripper motor after the overload error has ocurred. I tried testing a different motion file and the same thing happens, so not sure what's causing this.  
- What's next: Once again, I will have to try resolving this tomorrow.

### 2026-10-08

- What I did: I was able to find the source of the overload error coming from the gripper motor and replay a few of my 100 sim recordings on the real arm.
- What I learned: The error was coming from the gripper's motor receiving commands to close further than where the jaws actually stop. This may be due to a slight difference between the sim and real arm, so that's more evidence for GapONet's potential usefulness. The solution was to simply clip the gripper's range at about 15% above the minimum. I may experiment with this to find the minimum necessary value.
- What's next: I'll try to find the minimum clip % for the gripper's range that solves the overload issue, and then I'll start actually replaying all 100 of the sim recordings to train GapONet again.

### 2026-10-09

- What I did: I tested a gripper range clip percentage of 10 today and then replayed some more episodes on the arm. I've completed 25 of the 100 now.
- What I learned: A clip percentage of 10 on the gripper's range was not sufficient to prevent the motor overload error. 15% will have to do.
- What's next: I'll finish replaying the remaining 75 episodes on the arm tomorrow.

### 2026-10-10

- What I did: I replayed the remaining 75 sim recordings on the arm today.
- What I learned: There are definitely some noticable differences between the sim and real environments. For example, in the part of each motion where the arm would grip the vial in the sim, it stops slightly before the bottom of the workspace, which can look very strange. I'm hoping the data collected from replaying these motions will be effective training data for GapONet.
- What's next: I'll try to start training GapONet (again) on this new data tomorrow.

### 2026-10-11

- What I did: I converted the 100 new motion files to train and test splits and trained the GapONet MLP for 2,000 iterations.
- What I learned: I'm paying closer attention to something I noticed the last time I trained the GapONet MLP, which is that the "loss" (value function) curve seems to almost completely flatten out very early in training. This isn't necessarily a reliable indicator that the model isn't learning, but it's slightly less ideal than seeing a curve that's steadily decreasing.
- What's next: I'll evaluate some of the checkpoints tomorrow on the test split, and then I'll test them on the arm to see if the GapONet MLP trained on actual vial-to-rack motions gives better performance than the previous one just trained on the 50 generic SAGE motions.


### 2026-10-12

- What I did: I tested the new GapOnet MLP on the test split.
- What I learned: Similar to what I did on 09-07, I first tested the untrained `model_0.pt` checkpoint to get a baseline to compare to. It got the following error values for each of the 6 joints (lower is better):

  | Rotation | Pitch | Elbow | Wrist_Pitch | Wrist_Roll | Jaw
  | --- | --- | --- | --- | --- | --- |
  | 650.4403 | 389.1237 | 624.5501 | 739.1386 | 1712.7890 | 306.8308

  I then tested it again but on the final `model_1999.pt` checkpoint to see if the model actually learned to generalize to new motions during training, and got the following results:

  | Rotation | Pitch | Elbow | Wrist_Pitch | Wrist_Roll | Jaw
  | --- | --- | --- | --- | --- | --- |
  | 37.5411 | 18.7810 | 23.7041 | 10.3167 | 2.9108 | 4.5099

  This is obviously a pretty massive difference in error, suggesting that the MLP model definitely learned during training. I'm wondering why the error values for the untrained model were significantly larger than what I saw with the previous GapONet MLP when I tested it on 09-07. I'm also wondering why the reduction in error for each joint between `model_0.pt` and `model_1999.pt` is so much more drastic than what I saw with the previous MLP. I'm guessing this must be a result of the new training data. Maybe training on a single, consistent type of motion (moving vials to a rack) allowed the model to learn more effectively than when training on the 50 different, unrelated SAGE motions.

- What's next: These numbers look very promising, but I will need to actually test the new checkpoints on the arm to see if these promising results actually translate to anything meaningful.

### 2026-10-13

- What I did: I tested the new GapONet MLP on the actual arm today.
- What I learned: The arm still moves with the familiar jerky, oscillating motion that I saw before even when corrected with the new GapONet MLP. I'm now convinced that the issue was almost certainly not that the 50 generic SAGE motions did not resemble the actual tasks the arm would be doing, though training on the more realistic sim dataset was probably still a good idea. I'm now considering that either the MLP is not a suitable GapONet model in this case and I should experiment with training the DeepONet and/or Transformer architectures, or maybe it's a suitable model but the issue is GapONet's inference time may be adding delays between GR00T's predictions, which could be throwing things off. 
- What's next: The second hypothesis above can be tested fairly easily by simply measuring the GapONet MLP's average inference time and replacing its correction in the eval loop with a similar artificial delay to see if the jerky motion can be replicated somewhat even with no GapONet correction at all. I may perform this test tomorrow.

### 2026-10-14

- What I did: I performed the experiment I mentioned yesterday to test if the GapONet model's inference time was actually the source of the jerky motion. Instead of adding an artificial delay based on the average inference time of the model, I went with the much more obvious solution, which was to simply run inference with the GapONet model without actually applying the corrections to the arm.
- What I learned: The jerky motion resolves even the GapONet model is generating predictions but those corrections are not actually being applied to the arm. This rules out the possibility that the inference time itself was causing a delay that was interfering with GR00T's predictions, causing the weird motion. This means it's almost certainly a result of the actual predictions generated by the GapONet MLP. Perhaps the MLP is just not a suitable architecture for this task, and the inevitable next step is to try either the DeepONet or Transformer variant of GapONet. This is actually the result I was hoping to find, because it suggests that there may still be hope for GapONet, and the issue is simply with the MLP specifically. It also suggests that the inference time of GapONet may not be a major issue yet, which means perhaps even running a heavier architecture like DeepONet or a Transformer (which likely have longer inference times than the MLP) while doing inference with GR00T is still feasible.
- What's next: I may look into the DeepONet and Transformer variants of GapONet tomorrow and determine which, if any, I want to experiment with.

### 2026-10-15

- What I did: I looked into the possibility that the MLP model may not be the issue, and I may want to postpone switching architectures.
- What I learned: Considering the massive improvement in joint error between the `model_0.pt` and `model_1999.pt` GapONet MLP checkpoints, it seems the MLP is at least learning something, and I want to be absolutely certain that the MLP's predictions are actually the source of the weird motion I've been seeing on the arm. It would be a shame for a model that appears to be performing very well on paper to go to waste.
- What's next: I'm going to investigate the MLP model's outputs more closely to try to determine what might be causing the weird arm behavior.

### 2026-10-16

- What I did: I'm away from my main computer right now, so today I just learned a bit about the DeepONet architecture since that's the only one of the three GapONet variants that I'm unfamiliar with.
- What I learned: Admittedly not very much considering DeepONet actually seems pretty complicated. I did learn that DeepONet has actually been used extensively outside of robotics. I figured it was more of some niche, experimental model. I also learned that it contains two "sub-networks", a "trunk network" and a "branch network", whatever those are. 
- What's next: I found some videos that explain DeepONet, and tomorrow I think I'll probably watch at least enough to understand at a high level why DeepONet may have been chosen as the "default" GapOnet architecture, hence the name.

### 2026-10-17

- What I did: I watched a video about Deep Operator Networks (DeepONet) today.
- What I learned: If I understand correctly, DeepONet approximates an "operator" that maps "functions to functions", unlike a standard neural net that approximates a function which maps inputs to outputs. I'm likely simplifying things with that description. It was also mentioned that a DeepONet model that uses split branch and trunk networks can generalize better to this task than simply using a large MLP. This coincidentally seems very relevant to the issues I've been having with using the MLP variant of GapONet.
- What's next: I'll likely look into the MLP more closely as I mentioned a few days ago, however I'm becoming increasingly convinced that the DeepONet architecture may be worth trying.

### 2026-10-18

- What I did: I looked at the results from testing the most recent GapONet MLP and at the GapONet correction code to try to narrow down the source of the weird jerky motion despite significant improvements in joint error values.
- What I learned: I'm considering that the improvements in joint error values I saw between the `model_0.pt` and `model_1999.pt` checkpoints may appear significant, but this does not necessarily imply an effective or useful GapONet model in practice. I'm thinking of how I might train the MLP again differently before just discarding it for DeepONet and/or the Transformer architecture.
- What's next: I'll look for ways the model may have "cheated" during training just to minimize the joint error values, and I'll see if I can potentially resolve some of these and train the MLP again.

### 2026-10-19

- What I did: I learned about a possible source of the large improvements in joint error values between the checkpoints despite poor performance on the actual arm.
- What I learned: While this is part of the original GapONet design, passing the real arm's recorded positions as inputs could be allowing the model to "cheat" during training. Since the timesteps are so short, it can minimize the error significantly just by peeking at the next frame.
- What's next: I might try modifying the GapONet model to accept the actual target positions as an input rather than real positions and training to see if that has any effect.

### 2026-10-20

- What I did: I modified the GapOnet MLP to accept `dof_target_pos` (target positions) as an input instead of `dof_positions` (real positions) because `dof_positions` may have been allowing the model to "cheat" because it was "giving away the answer" during training, allow it to technically minimize the joint error without actually learning anything useful.
- What I learned: The change was surprisingly easy, and could potentially improve GapONet's performance. The training script seems to be working the same as before based on a quick test.
- What's next: I'll do another full training run of the GapONet MLP with this modification tomorrow.

### 2026-10-21

- What I did: I trained the GapONet MLP again, but this time using `dof_target_pos` as an input instead of `dof_positions`.
- What I learned: The loss curve decreased similarly to the previous model, so the model was definitely learning despite this modification. However, the curve was a bit higher this time, which is the result I was hoping to see. This suggests that the model might be "cheating" less by not getting to peek at the real `dof_positions` and just estimating a plausible solution simply as a means of minimizing the loss.
- What's next: I'll evaluate this new checkpoint tomorrow and decide where I want to go from there.

### 2026-10-22

- What I did: I tested the new GapOnet MLP on the test split.
- What I learned: Once again, I first tested the untrained `model_0.pt` checkpoint to get a baseline to compare to. It got the following error values for each of the 6 joints (lower is better):

  | Rotation | Pitch | Elbow | Wrist_Pitch | Wrist_Roll | Jaw
  | --- | --- | --- | --- | --- | --- |
  | 47.5899 | 51.9442 | 32.7431 | 21.2625 | 21.7419 | 25.5547

  I then tested it again but on the final `model_1999.pt` checkpoint to see if the model actually learned to generalize to new motions during training, and got the following results:

  | Rotation | Pitch | Elbow | Wrist_Pitch | Wrist_Roll | Jaw
  | --- | --- | --- | --- | --- | --- |
  | 38.8101 | 26.3446 | 27.8937 | 23.3140 | 50.1871 | 50.3566

  These results are a little disappointing. For some joints the `model_1999.pt` checkpoint even resulted in higher error values than the `model_0.pt` checkpoint, which is very counterintuitive. It suggests that either GapONet initially was "cheating" quite a bit by learning to just peek at adjacent real joint positions to make plausible enough predictions to simply reduce the loss/error without meaningfully learning, or something important was lost by using `dof_target_pos` as an input instead of `dof_positions`.

- What's next: I'm curious if GapONet would perform better if used during sim data collection rather than during deployment to correct the real arm's actions, since this is the "intended" usage mentioned in the course, and I seem to be making little progress in my attempts to make GapONet actually useful during inference time. I may start investigating this to see if GapONet can be salvaged for this project. To be fair, however, I have only tested the MLP architecture despite DeepONet being the intended model, hence the name GapONet. This may be worth investigating as well.

### 2026-10-23

- What I did: I investigated whether adapting GapONet for predicting corrections during sim data collection would be worth it. 
- What I learned: I've decided to take a break from the GapONet experiments. Considering the results I've seen recently, I'm thinking GapONet is probably not suitable in its current state for this specific robot, task, and the available training data for it, at least in the way I've set it up. I'm optimistic, however, that since GapONet is relatively new and a work in progress, that its repository and/or the NVIDIA course may be updated to work with the SO-101 specifically. The course even has a [Future Work: GapONet + GR00T Integration](https://docs.nvidia.com/learning/physical-ai/sim-to-real-so-101/latest/15-strategy4-sage.html#future-work-gaponet-gr00t-integration) section, and mentions that "This integration is under active development". Perhaps I just need to give it some time, or maybe there are alternative "gap-closing" models that function even better with the SO-101.
- What's next: I was interested in getting GapONet working because I wanted to see how well a GR00T model could perform if trained on mostly or entirely sim data, and I figured GapONet would help significantly with closing the inevitable sim-to-real gap. This would probably also make using reinforcement learning to train a model on the "vial-to-rack" task more feasible, which is an area I'd like to learn more about. However, considering the most significant improvement I've seen in the arm's performance on the task was from increasing the number of real training examples fromm 5 to 25, I'm curious about just how far I can improve its performance by training on even larger quantities of real data from my actual workspace. While this won't necessarily produce a GR00T model that generalizes very well to different workspaces, and the course is specifically titled "Train an SO-101 Robot From Sim-to-Real With NVIDIA Isaac", I think it will be a satisfying experiment. I'm aiming to train on 100 real examples, and this time I want to omit the sim examples. I will probably record at least another 25 of the remaining 75 I'll need tomorrow.

### 2026-10-24

- What I did: I recorded another 25 real episodes that will be part of the 100 that I'm going to fine-tune GR00T on.
- What I learned: Not really much today since I'm quite familiar with the recording process now.
- What's next: I'll record at least another 25 of the remaining 50 episodes that I need tomorrow.

### 2026-10-25

- What I did: I recorded yet another 25 real episodes that will be part of the 100 that I'm going to fine-tune GR00T on.
- What I learned: Again, not really much today since I'm already very familiar with the process of recording episodes. I have noticed, however, that now that I have a decent amount of experience with the teleop arm, my standards for what I consider a "good" episode seem to have increased.
- What's next: I'll record the remaining 25 episodes that I need tomorrow and then I'll be ready to fine-tune GR00T on the Brev instance once again.

### 2026-10-26

- What I did: I recorded the final 25 episodes for the 100 that I'm going to fine-tune GR00T on.
- What I learned: Once again, not  much today. I am, however, hoping to make some interesting discoveries when testing this new GR00T model.
- What's next: I'll figure out merging these 75 new real episodes with my previous 25 tomorrow, and I'll see if I can get the dataset onto the Brev instance and test the GR00T training script.

### 2026-10-27

- What I did: I tried merging my previous 25 real episodes with the new dataset of 75.
- What I learned: I was having some issues running the dataset conversion script on the Brev instance. I think it has something to do with the `lerobot-edit-dataset` merge command.
- What's next: I'll try to figure out this dataset merging issue tomorrow so I can test the GR00T fine-tuning script on the new dataset.

### 2026-10-28

- What I did: I was able to resolve the dataset merging/conversion issue.
- What I learned: I believe the issue was that the older version of lerobot I was using would for some reason merge all `.parquet` files into a single one, but only in the dataset's `/metadata` folder, rather than maintaining the original split. Using the newest version of lerobot fixed this. I was able to start the GR00T fine-tuning script and watch it start completing training steps with no errors.
- What's next: I'll try to start a full GR00T fine-tuning run tomorrow.

### 2026-10-29

- What I did: I started fine-tuning GR00T on the Brev instance again today. I only did a partial training today run due to time constraints.
- What I learned: I didn't really learn much today since I'm now quite familiar with the process of starting the GR00T fine-tuning script. I do wonder, however, what hyperparameters exist for GR00T, and how they were chosen for this course. Maybe this would be worth looking into in more detail in the future.
- What's next: I'll finish the full GR00T fine-tuning run tomorrow when I have more time.

### 2026-10-30

- What I did: I finished fine-tuning GR00T on the Brev instance today.
- What I learned: Again, I didn't really learn much today since I essentially just repeated what I did yesterday.
- What's next: I'll test the new `checkpoint-20000` checkpoint on the arm tomorrow to see how fine-tuning GR00T on a larger volume of entirely real recordings will impact its performance. I'm quite optimistic about how it will perform.

### 2026-10-31

- What I did: I tested the new `checkpoint-20000` GR00T checkpoint on the arm today.
- What I learned: The new `checkpoint-20000` checkpoint trained on 100 real examples seems to perform a bit better than the previous one trained on 25 real and 100 sim examples. I'm wondering if training on even more examples would make a meaningful difference in performance.
- What's next: I'll decide where I want to go from here with this course/respository tomorrow.

### 2026-11-01

- What I did: I decided to do something a bit different today. I feel like, despite using them extensively in this course/repository, I don't have an intuitive and thorough understanding of how certain components actually work, like the GR00T model and some others, like Isaac Sim. I've decided to investigate these in more depth instead of performing more experiments, starting with the GR00T model. I have picked up somewhat of an understanding of how it works, but I have not directly investigated the exact architecture, how it was trained, etc. Today, I watched some videos and did some research on the GR00T model.
- What I learned: I've been referring to the model as the "GR00T" model, but it's specifically "GR00T N1.6". It's a vision-language-action (VLA) model with a "two-brain" design, composed of a "slow thinking" "system 2" vision-language model (VLM), and a "fast thinking" "system 1" diffusion transformer (DiT). The system 2 vision-language model in GR00T N1.6 specifically makes use of the NVIDIA Cosmos-2B VLM, and system 1 is a 32-layer diffusion transformer.
- What's next: I'm curious about what these 2 systems look like in the actual GR00T N1.6 code, and may investigate that tomorrow.

### 2026-11-02

- What I did: I read some of the model code in the [Isaac-GR00T repository](https://github.com/NVIDIA/Isaac-GR00T/tree/main) today.
- What I learned: One thing I found interesting is that the `Gr00tN1d7` model uses a `Qwen3Backbone` class as the "slow thinking" "system 2" vision-language model that I mentioned yesterday. It's a bit confusing, but this actually is the NVIDIA Cosmos-Reason2-2B model, which is based on the Qwen3-VL-Instruct architecture. It's also interesting to see that the actual forward pass of `Gr00tN1d7` is literally just:
  ```python
  backbone_outputs = self.backbone(backbone_inputs)
  action_outputs = self.action_head.get_action(backbone_outputs, action_inputs, options)
  ```
  where `backbone` is the Cosmos-Reason2-2B model, or "system 2", and `action_head` is the diffusion transformer action head, or "system 1". It seems surprisngly simple, and the heavily simplified diagrams portraying GR00T as a "two-brain model" with two "systems" aren't actually that far off.
- What's next: I'm still curious about the GR00T model, specifically with how it was trained. I may investigate this in more detail tomorrow.

### 2026-11-03

- What I did: I looked into how the newest GR00T N1.7 was pretrained today.
- What I learned: Apparently GR00T N1.7 was pretrained on about 32K hours of real demonstrations, about 20k of which was "EgoScale" egocentric video data, or first-person human video data. This is by far the most interesting part, because these egocentric recordings were essentially just of people doing random everyday tasks, not of them teleoperating robots or even doing tasks that GR00T was necessarily likely to be used for with an actual robot. What's especially mind-boggling is that the model's performance seemed to improve dramatically with more human data, probably by allowing the model to learn generic patterns in the physical manipulation of objects.
- What's next: I've suddenly become eager to benchmark my GR00T model in some objective way on the vial-to-rack task. I have some ideas for how I might create a consistent, repeatable evaluation setup in my workspace that I might experiment with tomorrow.

### 2026-11-04

- What I did: I made some modifications to the `so101_eval.py` script today to allow me to efficiently track evaluation trials. At the end of each trial (due to ending early by pressing the spacebar, or due to reaching some timeout duration), I'm now able to input if the model/arm succeeded or failed at the vial-to-rack task (defined by some objective criteria I will need to determine and document here), failure category, and optional failure notes. This should make performing a large number of evaluation trials more feasible.
- What I learned: I suppose I learned that this system is actually surprisingly convenient, and I probably should have investigated evaluating/benchmarking the various GR00T checkpoints like this long ago. I also accidentally made another promising discovery today, which was that by reverting from my "temporal ensembling" version of the `so101_eval.py` script (implemented a while back due to jerky movements) to the original script, I'm almost certain the model's performance has improved drastically. I have a feeling these upcoming benchmarks will have some impressive results considering the performance I saw today.
- What's next: I will perform some serious eval trials tomorrow using this new system, after I've defined my exact criteria for success" and "failure".

### 2026-11-05

- What I did: I simplified the evaluation system by removing the failure categories for now and just considering success to be whenever a vial was placed in the rack, and failure to be whenever the time limit of 30 seconds is exceeded. I performed 20 trials using an identical workspace setup every single time, with the rack, vials, and foam mat all in specific marked locations.
- What I learned: For these 20 trials, the model achieved a 100% success rate. I'm honestly very impressed. It seems GR00T N1.6 is quite effective at this task with this particular workspace setup, despite fine-tuning on arguably a relatively small dataset. It also performed these trials with impressive speed. The average recording length in my dataset of 100 real examples was 11.52s. While I was technically ending these evaluation trials immediately after the vial was placed in the rack rather than at the home position like in the real dataset recordings, the longest evaluation trial was only 12.31s. I'd imagine the average duration of a full "vial-to-rack task" performed by GR00T N1.6, including returning to the home position, is probably fairly close to the average dataset recording duration. This makes sense of course, since the model is effectively trying to replicate the dataset it was trained on, however I'd expected the model to need a bit longer than a human.
- What's next: I may perform some more trials of this relatively simple task, however I'm more curious about how the performance changes with more complex or "out-of-distribution" tasks, and if it might even be able to generalize to tasks that are significantly different from the recordings.

### 2026-11-06

- What I did: I evaluated the GR00T N1.6 checkpoint on 20 trials of a slightly different workspace scenario today, which was mostly identical to the one from yesterday, however this time a single vial was already in the top left slot of the rack.
- What I learned: Interestingly, the model performed significantly worse at this scenario, despite it only being slightly different from the one I tested it on yesterday where it achieved a 100% success rate. Today, it only placed a vial in the rack for 6 of the 20 trials before the 30 second timeout, so it achieved a 30% success rate. It seemed to have no issues with actually picking up the vial and bringing it to the rack, which it was able to do for all 20 trials. It just, for some reason, consistently had trouble actually aiming and inserting the vial into the slot. What's also interesting is that for all 20 trials, it always seemed to move decisively to the top right slot of the rack, before it would confidently drop the vial and usually completely fail to get it into the slot. I'm not sure why it preferred this top right slot so much. I think that, and the fact that it seemed to drop the vial without much hesitation or adjustment, is likely some quirk of how I performed the demonstrations in the dataset of 100 real recordings. Perhaps I should have included more "awkward" scenarios where the vial isn't perfectly vertical for whatever reason, and maybe I should have diversified the slot choice a bit more.
- What's next: I will take note of these scenarios where the model underperforms, try to identify common patterns, and likely do some sort of targeted data collection and fine-tune again with the original 100 recordings as well as these new "supplemental" demonstrations. Tomorrow, I will evaluate the model on a slightly different scenario.

### 2026-11-07

- What I did: I tested the GR00T model on another 20 trials of a slightly different scenario today. In today's scenario, the only difference was that I added a second vial to the rack in the bottom left slot, just below the one from yesterday. The arm now only has a single vial towards the right of the workspace to pick up. 
- What I learned: The model achieved a 0% success rate today on the 20 trials of this scenario. It almost always failed in the exact same way, leading to it running out of time. Each trial essentially looked like the following: the arm quickly grabs the vial from the far right of the workspace, it takes a very long time to bring it to the rack (or sometimes even seems confused and drops it in the middle of the workspace), then it drops it horizontally either right over the top right slot, or somewhere between the top and bottom right slots. I find it very interesting that the performance seems to be so heavily influenced by simply adding a vial or two to the rack. It's also interesting that the model has not yet had any trouble actually picking up vials, only with placing them in scenarios where there's already a vial in the rack. In fact, I believe the arm has picked up a vial for all 60 trials I've performed so far, and usually fairly early in each trial with almost no hesitation. One potential confounder, however, is that in these past two scenarios, I moved the leftmost vial or vials from the row of 3 sitting on the foam mat into the rack. This means the arm is forced to grab a vial from the center or far right of the workspace, rather than its preferred leftmost vial that I believe it picked up every single time in the first scenario. This preference is likely a result of how I would prefer picking up the leftmost vial during the 100 real recordings. I'm curious to see if the drop in performance is related to a vial or two being in the rack, or if it's actually a result of the positions of the vials on the mat. This seems like a plausible explanation considering the arm takes a long time to actually bring the vial from the right side of the workspace to the rack on the left, and sometimes even freezes up in the middle. I'm considering that maybe the longer travel time from mat to rack could be causing the drop in performance in both of the most recent scenarios.
- What's next: I might test another scenario tomorrow where I keep a vial or two in the rack, just as I did today or yesterday, however they will be taken from the rightmost vials sitting on the mat, so the arm will have access to its preferred, leftmost vial. This may help narrow down if the source of this recent decline in performance is related more to the additional vial(s) already being present in the rack, or the position of the vials on the mat.

### 2026-11-08

- What I did: I tested the GR00T model on yet another 20 trials of another workspace scenario today. This scenario was mostly identical to the one that I performed on 2026-11-06, where there's a single vial already in the top left slot of the rack, however the difference this time is the remaining 2 vials on the mat were "left-aligned", so there's a vial just to the right of the rack this time where before this was treated as an "empty" space where the vial in the rack had been taken from.
- What I learned: The model achieved a 100% success rate on today's 20 trials. That's quite a drastic improvement from the nearly identical scenario tested on 2026-11-06, which only achieved a 30% success rate, for a change as simple as shifting the vials on the mat one position to the left. I think this pretty much debunks the hypothesis that the decline in performance in the scenarios tested on 2026-11-06 and 2026-11-07 had anything to do with the actual presence of a vial or vials in the rack. This is supported by the fact that the arm seemed to have almost no trouble at all inserting vials into the top right slot of the rack, which it just failed every attempt at yesterday. This also suggests that there wasn't necessarily anything "special" about the top left slot which the model seemed to prefer for all 20 trials performed on 2026-11-05, and if it's unavailable like in today's scenario, the model will gladly choose the top right slot instead with almost no discernible difference in performance. What's interesting is that, similar to how the model chose that top left slot for every single trial on 2026-11-05, the model placed a vial in the top right slot of the rack for all 20 trials today. It's strange how consistent this behavior is. Again, this is likely another quirk learned from how I would perform the recordings. I think today's results ultimately suggest that perhaps the decline in performance is related to the distance of the vials on the mat from the rack. One hypothesis is that the model gets "confused" due to the additional travel time. I actually noticed something resembling this yesterday. On certain trials of the 2026-11-07 scenario, the arm would appear to get confused and freeze up around the center of the workspace, sometimes even dropping the vial on the mat. I'm wondering if this is also the result of the composition of my dataset that GR00T was fine-tuned on. I'm very tempted to go through my dataset of 100 examples and record some statistics about vial positions and such, since it may explain some of the behaviors I've been seeing. 
- What's next: I will repeat today's modification and another 20 trials for the scenario tested yesterday (2 vials already in the rack) for thoroughness, and to completely rule out the "vial(s) already in the rack decreases success rate" hypothesis.

### 2026-11-09

- What I did: I evaluated GR00T on 20 trials of the scenario from 2026-11-07 (2 vials already in the rack) but with yesterday's modification, where the single remaining vial on the mat is in the leftmost position, just to the right of the rack.
- What I learned: Once again, the model achieved a 100% success rate on today's 20 trials, and as usual it placed the vial in the top right slot of the rack every single time, for whatever reason. As expected, I think this pretty much confirms that the decline in performance in the scenarios tested on 2026-11-06 and 2026-11-07 was at least not the result of the presence of a vial or vials already in the rack.
- What's next: As I mentioned yesterday, I'm thinking some of the behaviors I'm seeing are most likely a result of the composition of my dataset and how I typically performed the demonstrations. I'm curious if there is a significant bias towards picking up a vial in the leftmost position of the ones available on the mat, or one that's fairly close to the right side of the rack. I'm also curious if there's a pattern of placing the vial in the top right slot specifically since the model seems to have such a strong preference for it. This information would likely be very useful for determining what sort of "supplemental" or "corrective" data I might want to collect for future fine-tuning experiments to improve some of the model's weaker areas. Tomorrow I think I will go through at least part of my dataset of 100 examples and record some information about the positions of vials during the demonstration.

### 2026-11-10

- What I did: I went through the first 25 examples of my dataset of 100 real recordings and recorded data about the vial positions during each demonstration. Specifically, I took note of the occupied slots in the rack at the start of the demonstration, the "index" of the vial on the mat relative to the others to the left and right of it, if there are any, and the slot in the rack where the selected vial was placed.
- What I learned: I added a basic script that outputs various statistics from this data. I'm already starting to see some familiar patterns, and some biases or imbalances that I had hypothesized. For example, at least in this subset of 25 examples, the "destination selection rate" normalized by slot availability for the top left slot was a whopping 72.7%. This aligns with the strong preference I noticed in GR00T for placing vials in that top left slot. 
- What's next: I'll likely finish up recording data for the remaining 75 examples in the dataset tomorrow and then regenerate these statistics for the full dataset.

### 2026-11-11

- What I did: I recorded the vial position data for the remaining 75 episodes in my dataset.
- What I learned: I'm noticing many imbalances in this dataset. For example, certain initial rack configurations, like a vial in the bottom right slot where the other 3 slots are empty, didn't even appear once in the dataset. Others only appeared a single time. This was somewhat intentional, actually, because during the recordings I would typically insert vials into the furthest available slot because I figured it might be difficult going over or around a vial to insert one in a slot behind it. However, in practice, this may not be ideal, because while the initial goal was to make things easier for the model by trying to encourage it to insert vials in the furthest available slots, it may actually just produce a model that's less robust and doesn't generalize as well.
- What's next: I'll review these results more thoroughly tomorrow. I want to find some way of determining objectively which specific combinations of initial rack configuration, mat vial index, and destination slot a new supplemental dataset should be composed of, and in what ratios. At some point I also may perform some more tests on new types of "scenarios", and I may consider some entirely different types of tests.

### 2026-11-12

- What I did: I added a script that estimates target supplemental dataset collection percentages for combinations of initial rack configuration, mat vial index, and destination slot, based on the data I collected from my dataset of 100 examples. It calculates weights for each of the 48 possible combinations based on their prevalence in the previous dataset, and for each combination outputs a target percentage and count based on a total supplemental dataset "budget".
- What I learned: Of the 48 possible combinations of initial rack configuration, mat vial index, and destination slot, only 16 of them appeared in the dataset of 100. For a supplemental dataset budget of 100 more examples, there are 27 combinations that will require about 3 examples each, and 5 that will require 1. This should greatly diversify the examples GR00T is fine-tuned on, potentially allowing it to generalize better and be more reliable in a variety of scenarios.
- What's next: Before I start collecting supplemental data, I want to evaluate the current GR00T checkpoint further on some new scenarios. I will investigate this further tomorrow.

### 2026-11-13

- What I did: I investigated alternative evaluation "scenarios" to test the GR00T model on.
- What I learned: All of the scenarios I've tested GR00T on are very simple and fairly "in-distribution", meaning they closely resemble the type of data I collected and fine-tuned the model on. In addition to evaluating on these scenarios, I may want to try some that actually test how the model generalizes to less familiar scenarios. This could involve testing the extremes of rack, vial, and mat positions. For example, I could try placing the rack in the center or even the right side of the workspace, despite GR00T only fine-tuning on examples where it appeared on the left. Another example is different vial rotations, like rotations of 45 or even 90 degrees.
- What's next: Tomorrow I may define some of these "generalization scenarios" and begin evaluating GR00T on them.

### 2026-11-14

- What I did: I decided to keep the rack and mat positions fixed during evaluations and only focus on vial positions, and rotation is something I had not tested yet. So, I tested the GR00T model on a new scenario today, which involves a setup almost identical to the most recent one that I tested on 2026-11-09, except the vial on the mat is rotated to the right by about 45 degrees.
- What I learned: The model achieved a 65% success rate (13/20 trials) on today's scenario. It had no trouble picking up the rotated vial, and actually only failed when attempting to insert this vial into the rack. It failed in the same way every time, which was by not properly aiming the vial to insert it into the slot, causing it to catch on the rack and become tilted horizontally shortly before the arm would drop it, failing to insert it in the slot. Interestingly, this was almost exactly the same type of failure that I noticed during the scenarios I tested on 2026-11-06 and 2026-11-07. I'm now wondering if all of these failures are correlated in some way despite the slightly different initial conditions in these scenarios. Another thing today's evaluation brought to my attention is that the arm has essentially no concept of "error correction". None of the 100 examples I collected and fine-tuned it on ever included any sort of significant mistakes that got corrected, like dropping a vial and picking it up again, because I figured fine-tuning on only the highest quality examples would be optimal. Currently, when the arm drops a vial, it just sort of seems to give up and wander off. I'm wondering if intentionally including some failures and corrections could actually be useful for recovering from these mistakes I've been noticing.
- What's next: I'm also considering testing the model on another scenario where the vial is rotated to the right by 90 degrees, which I'm expecting it to struggle a lot more with since I believe none of the 100 examples I fine-tuned on had vials on the mat with that much rotation. I'm also debating repeating these two scenarios for left rotations to be thorough.

### 2026-11-15

- What I did: I tested the GR00T model on another scenario very similar to the one from yesterday, however today the vial was rotated to the right by about 90 degrees instead of 45.
- What I learned: The model achieved a 0% success rate on this scenario. Apparently rotating the vial to the right just an additional 45 degrees produces drastically different results. The arm failed to pick up the vial even once, and would usually either appear to get stuck and just continuously open and close its gripper next to the vial, or it would just immediately seem confused and slowly wander off to the right of workspace. This is almost certainly because I had little to no examples in my dataset of 100 that I fine-tuned GR00T on where vials were placed horizontally like this.
- What's next: I think I may repeat the scenarios I tested yesterday and today, but with rotations to the left instead of to the right. I've decided to limit rotations to 90 degrees for now for simplicity, but perhaps at some point I will want a model capable of picking up vials rotated by any amount.

### 2026-11-16

- What I did: I tested the GR00T model on yet another scenario similar to the one from 2026-11-14, however today the vial was rotated to the left by about 45 degrees instead of to the right.
- What I learned: The model also achieved a 0% success rate on this scenario. I find this somewhat surprising because it's significantly worse performance than I saw with the scenario testing a rotation to the right by 45 degrees (65% success rate) despite the only difference being the direction the vial was rotated. I was actually expecting it to achieve a higher success rate with a left rotation because the vial is placed somewhat to the left of where the arm is mounted, so it seems slightly less awkward for the arm to grab than a vial rotated to the right. 
- What's next: I'll repeat the scenario I tested yesterday but with a 90 degree rotation to the left instead of to the right, however considering yesterday's and today's results I'm not really expecting a non-zero success rate.

### 2026-11-17

- What I did: I repeated the scenario I tested on 2026-11-15, but this time with a 90 degree rotation to the left instead of to the right. 
- What I learned: Once again, the model achieved a 0% success rate on this scenario. For some reason, for all 20 trials, the arm would seem to just sort of freeze up and do nothing for the entire trial. This is noticably different behavior than what I saw on 2026-11-15 where the arm would at least make an attempt to approach the vial. I'm wondering if this difference in behavior might be due to the blue cap of the centrifuge vial being obstructed by the rack from the perspective of the external workspace camera. Perhaps GR00T learned to use this cap as an indicator of the vial's direction or something similar, and without seeing that it just becomes very confused.
- What's next: I'm thinking this is a sufficient number of scenarios to test GR00T on for now. I think I might make a table or diagram of these so they're all organized in one place. Then I will likely begin collecting data for another fine-tuning run using the script I added on 2026-11-12.

### 2026-11-18

- What I did: I made the following diagram of the 9 scenarios I've tested the GR00T model on so far:
![SO-101 vial to rack scenarios](./Vial%20To%20Rack%20Scenarios.drawio.svg)
This should make talking about scenarios easier.
- What I learned: Not much today since this was a fairly simple task.
- What's next: I'm probably going to make a table of success rates so far on all of these scenarios.

### 2026-11-19

- What I did: I added a script to read my evaluation results CSV from testing GR00T on the 9 scenarios and output a `scenario_summary.csv` and an `overall_summary.csv`, which I converted to the following two markdown tables:
  | scenario_id | total_trials | successful_trials | failed_trials | success_rate_pct | avg_duration_s | avg_success_duration_s |
  |-------------|--------------|-------------------|---------------|------------------|----------------|------------------------|
  | A           | 20           | 20                | 0             | 100.0            | 10.55          | 10.55                  |
  | B           | 20           | 6                 | 14            | 30.0             | 26.29          | 17.57                  |
  | C           | 20           | 0                 | 20            | 0.0              | 30.04          |                        |
  | D           | 20           | 20                | 0             | 100.0            | 11.95          | 11.95                  |
  | E           | 20           | 20                | 0             | 100.0            | 10.97          | 10.97                  |
  | F           | 20           | 13                | 7             | 65.0             | 18.18          | 11.81                  |
  | G           | 20           | 0                 | 20            | 0.0              | 30.04          |                        |
  | H           | 20           | 0                 | 20            | 0.0              | 30.03          |                        |
  | I           | 20           | 0                 | 20            | 0.0              | 30.03          |                        |

  | total_scenarios | total_trials | successful_trials | failed_trials | success_rate_pct | avg_duration_s | avg_success_duration_s |
  |-----------------|--------------|-------------------|---------------|------------------|----------------|------------------------|
  | 9               | 180          | 79                | 101           | 43.89            | 22.01          | 11.75                  |
- What I learned: I learned that the current GR00T checkpoint achieves an overall success rate of 43.89% across the 9 scenarios. This isn't amazing but not terrible either. I think this number can be increased drastically through targeted supplemental data collection and fine-tuning. 11.75 seconds per trial is also actually a fairly reasonable average duration. 
- What's next: I'll try to start collecting some of this new supplemental data using estimates from the script I added on 2026-11-12. I may also add in rotations of the vials while collecting examples considering the model seems to struggle with those. 

### 2026-11-20

- What I did: I made some changes to the script I added on 2026-11-12. It now only outputs combinations of initial rack configuration, mat vial index, and destination slot that never appeared in my previous dataset of 100 real demonstrations, instead of using an arbitrary inverse-frequency weighting approach. It also outputs randomly sampled orientations for each vial on the mat, including either vertical orientations, rotations right or left by 45 degrees, or rotations right or left by 90 degrees.
- What I learned: I'll be collecting another 100 examples, which will be composed of 3-4 examples each of 32 combinations of initial rack configuration, mat vial index, and destination slot that were missing from my previous dataset that I fine-tuned GR00T on.
  Below is an example output for 10 demonstrations, where vial slot indices represent the 4 slots in the rack traversed clockwise, starting at the top left. `initial_vial_slots` represent which slots are already occupied by vials, and `chosen_vial_mat_index` represents which vial on the mat should be picked up relative to the others, if any, from left to right.
  
  | initial_vial_slots | chosen_vial_mat_index | chosen_vial_slot | mat_vial_0_orientation | mat_vial_1_orientation | mat_vial_2_orientation |
  |--------------------|-----------------------|------------------|------------------------|------------------------|------------------------|
  | 0                  | 1                     | 3                | vertical               | 90_right               |                        |
  | 0                  | 1                     | 2                | 90_right               | vertical               |                        |
  | 02                 | 0                     | 3                | 45_right               |                        |                        |
  | 0                  | 1                     | 2                | 45_left                | 90_right               |                        |
  | Empty              | 1                     | 2                | 45_left                | vertical               | vertical               |
  | 2                  | 1                     | 0                | 45_right               | vertical               |                        |
  | Empty              | 1                     | 2                | 45_right               | 90_right               | 45_left                |
  | Empty              | 2                     | 3                | vertical               | 90_right               | 45_right               |
  | 2                  | 0                     | 0                | vertical               | vertical               |                        |
  | 1                  | 1                     | 3                | vertical               | 45_right               |                        |
- What's next: I'm going to try collecting about 30-50 of these examples tomorrow.

### 2026-11-21

- What I did: I just recorded the first 10 of the 100 examples of my new "supplemental" dataset data using the combinations I generated yesterday because I was short on time.
- What I learned: While I had planned yesterday to record 30-50 of these demonstrations, I'm realizing now this approach of setting up very specific workspace configurations takes significantly longer than simply randomizing it, like I did for my previous dataset of 100 examples. I'm also realizing some potential limitations of this approach. The vial positions seem very artificial and predictable. This could potentially result in a GR00T model that does well on the scenarios I've been testing it on, but is brittle with any other slightly different workspace configurationos. I suppose this approach of collecting supplemental data that specifically resembles the evaluation scenarios is arguably a version of the classic data leakage problem. I've decided to reframe this new dataset as an experiment to test the magnitude of improvement in success rate on the evaluation scenarios that I can expect from a certain amount of targeted "supplemental" data, if any, rather than an optimal approach for large-scale data collection. Long-term, I suspect that this very rigid approach to collecting examples is potentially not ideal compared to a large amount of random, unstructured examples.
- What's next: One solution that could diversify things is randomizing the vertical positions of the vials on the rack, since part of why their positions look so artificial is that they're always aligned perfectly in a single row. I may modify the script to also output randomized vertical positions for the vial(s) on the mat, likely something like "top", "center", and "bottom".

### 2026-11-22

- What I did: I modified the collection plan script to also output `mat_vial_0_position`, `mat_vial_1_position`, and `mat_vial_2_position` columns which specify random vertical positions of the vial(s) on the mat to diversify the configurations a bit more, where the position options are `top`, `center`, or `bottom`. I also collected another 20 examples, but this time including these random vertical positions.
- What I learned: While it felt strange at first, I'm getting more efficient at setting up these very specific workspace configurations before each demonstration. I also think these configurations look a bit more realistic and diverse now that the vertical position of each vial on the mat is also randomized.
- What's next: I'll try to record another 10-20 examples tomorrow.

### 2026-11-23

- What I did: I just recorded 10 more demonstrations today, so I'm at 40 now.
- What I learned: Not much, unless you count becoming more efficient at setting up these workspace configurations. 
- What's next: I'll record another 10-20 examples tomorrow.

### 2026-11-24

- What I did: I recorded another 10 examples today, so now I'm at 50.
- What I learned: Again, not really much today. I'm hoping to record some larger batches over the next few days to get this recording process done sooner.
- What's next: I'll record another 10-20 demonstrations on the arm tomorrow.

### 2026-11-25

- What I did: I recorded yet another 10 demonstrations today. I've completed 60 of the 100 now.
- What I learned: Once again, there wasn't much to learn today besides improving at setting up these demonstrations.
- What's next: I'm aiming to record at least 20 examples tomorrow, so I should be able to start fine-tuning GR00T soon.

### 2026-11-26

- What I did: I recorded another 20 examples today, bringing me to 80 total.
- What I learned: Again, not much. I'm hoping the evaluation process of the new GR00T checkpoint after fine-tuning on this new supplemental data will be a bit more educational than these recording sessions.
- What's next: I'll finish up recording the final 20 episodes tomorrow. I'll start fine-tuning GR00T either right after that or on Saturday.

### 2026-11-27

- What I did: I recorded the final 20 demonstrations today.
- What I learned: once again, there wasn't much to learn today. Tomorrow should be more interesting if I have time to evaluate the new GR00T checkpoint after fine-tuning.
- What's next: I'll merge this new dataset of 100 with the previous one and start fine-tuning GR00T on the 200 examples tomorrow.

### 2026-11-28

- What I did: I merged my new dataset of 100 examples with the previous one and fine-tuned GR00T on this merged dataset of 200 examples today.
- What I learned: I did some quick tests of the new model, and it seems promising. It's not perfect, but it's noticably better at some situations which the previous model struggled with, like rotated vials or vials towards the right of the mat. I'm fairly confident this model will achieve a success rate greater than 43.89% across the 9 evaluation scenarios, which was what the previous model achieved.  
- What's next: I'll start repeating the same 9 scenarios I tested the previous model on with this new model to see how much better it performs, if at all.

### 2026-11-29

- What I did: I tested the new GR00T model (`checkpoint-20000`) on scenario A in the diagram I added on 2026-11-18.
- What I learned: Interestingly, this model actually performed worse at this scenario than the previous model. It only achieved a success rate of 80%, while the previous model achieved 100%. This is very surprising because I was not expecting a model trained on an even larger, more diverse dataset to perform worse at a scenario the previous model got a perfect score on. I'm not sure what caused it to fail 4 trials, however it consistently failed in the same way, which was not properly inserting the vial into the rack before dropping it, causing the vial to fall horizontally on top of the rack. In all 4 of these trials, the model did actually grab a second, different vial from the mat, however it also consistently failed to insert this one in the rack in almost the exact same way. I'm noticing a pattern of the arm/model seeming to perform quite well right up to the moment it needs to insert a vial into the rack, where it seems to be indecisive about which slot to choose. Perhaps part of the issue is that, for this task, there is no clear indication in the training data of which open slot a vial should go in, and there's no real rhyme or reason to the slot choice. The model's confusion during inference may be completely understandable then. Maybe simply training on even more examples specifically of this moment the vial gets inserted could improve this.
- What's next: I'll test this new model on scenario B tomorrow.

### 2026-11-30

- What I did: I tested the new GR00T model on scenario B today.
- What I learned: This model achieved the exact same success rate of 30% which the previous model did when I first tested it on the scenario on 2026-11-06. It failed in the exact same way as well, which was by not properly inserting the vial into the rack and dropping it horizontally on top of it. This seems to be a recurring theme in these scenarios. The only difference is it seemed to choose the bottom right slot of the rack sometimes instead of exclusively preferring the top right. I'm hoping this new model at least performs a bit better at scenarios involving rotations of vials. 
- What's next: I'll test the model on scenario C tomorrow.

### 2026-12-01

- What I did: I tested the new model on scenario C today.
- What I learned: I accidentally made a very interesting discovery today. The new model achieved a 100% success rate on scenario C today. That's such a drastic improvement over the 0% success rate that the previous model achieved that I decided to perform a quick sanity check. I tested the previous model again on this scenario which it failed every single time at before. The performance was actually almost identical to that of the new model, and it had no trouble inserting the vials into the rack. This was baffling because it was clearly performing significantly better than it did before using the exact same model on the exact same scenario. I think I've figured it out, and I'm almost certain now that what was happening with some of the scenarios that the models achieved poor performance on was the external and wrist camera port numbers were swapped. This is supported by the fact that at times I noticed the Rerun views were incorrectly labeled with "front" and "wrist". I thought nothing of this considering the models still performed reasonably well, and figured it was just some sort of bug with Rerun. I tested the previous model on scenario C again after manually swapping these port numbers to the incorrect configuration and I noticed the familiar confusion, slow movement, and failure to insert the vial in the rack. What's especially bizarre, however, is that despite these incorrect camera port numbers, the model was still able to pick up a vial and bring it near the rack, and at times even insert it, however it was noticably slower and less precise than usual. This is extremely interesting because it suggests that the GR00T model is somehow generalizing to situations where the camera feeds themselves are swapped despite never training on that configuration. What's unfortunate, however, is I'm not sure for which of my previous evaluation scenarios these port numbers were swapped, and these trials will have to be repeated for a fair evaluation. To save time, I'm just going to assume that trials that achieved less than a 100% success rate should be repeated. This will include scenarios B, C, F, G, H, and I for the previous GR00T checkpoint, and A and B for the most recent model.
- What's next: I'll test the previous model again on scenario B tomorrow.

### 2026-12-02

- What I did: I tested the previous model on scenario B again today, but this time making sure the correct camera port numbers were assigned.
- What I learned: The model succeeded at 11 of the 20 trials, which equates to a 55% success rate. This is a significant improvement over the 6 successful trials (30% success rate) achieved the last time I evaluated the model on scenario B. It also seemed to fail in a slightly different way than I described the last time, typically dropping the vial while for some reason trying to insert it in the already-occupied top left slot, where the last time it would drop it while trying to insert it in the free top right slot, or somewhere between the top right and bottom right. It's hard to say if this improvement is actually due to the camera ports being previously swapped and now in the correct configuration, but the behavior did seem a bit different.  
- What's next: I'll test the previous model on scenario C again tomorrow.

### 2026-12-03

- What I did: I tested the previous model on scenario C again today.
- What I learned: The model succeeded at 8 of the 20 trials, so it achieved a 40% success rate. This is a massive improvement over the 0% success rate it achieved the last time I tested it on this scenario. I'm thinking this previous low success rate was almost certainly due to the camera port numbers being swapped, and that's why testing on the scenario again with the correct port numbers led to such a significant improvement.
- What's next: I'll test the previous model on scenario F again tomorrow.

### 2026-12-04

- What I did: I tested the previous model on scenario F again today.
- What I learned: The model succeeded at 9 of the 20 trials, so it achieved a 45% success rate. This is actually slightly worse performance than it achieved previously on this scenario, which was 13 successful trials, or a 65% success rate. This does seem like a plausible success rate to achieve though, and the decrease in performance could just be due to random chance or slight variations in the workspace setup. I think it's entirely possible that the camera port numbers weren't swapped when testing it previously, and the consistently lower performance is just an expected result of testing the model on rotated vials, which it wasn't trained on specifically.
- What's next: I'll test the previous model on scenario G again tomorrow, and possibly H as well if I have time.

### 2026-12-05

- What I did: I tested the previous model on scenarios G and H again today.
- What I learned: The model achieved a success rate of 0% on scenario G, and 15% (3/20) on scenario H. The last time I tested this model on these scenarios, it achieved a success rate of 0% on both. I think the slight improvement on scenario H in this case is likely just due to random chance or slight variations in how the scenario was set up. I'm thinking it's entirely possible the camera port numbers were actually correct the last time I tested the model on these scenarios.
- What's next: I'll test the previous model on scenario I again tomorrow, and then I'll probably test the new model on scenario A again as well.

### 2026-12-06

- What I did: I just tested the previous model on scenario I again today because I was short on time.
- What I learned: The model achieved a 0% success rate on this scenario, which is the same performance it achieved the last time. For every trial, the arm just seemed to freeze up and wander off, similar to the behavior I saw previously on 2026-11-17. I think it's possible the camera port numbers were not swapped the last time I tested the model on this scenario, and the poor performance may be due to a lack of training on examples with vials rotated to this degree.
- What's next: I'll test the new model on scenario A again tomorrow.

### 2026-12-07

- What I did: I tested the new model on scenario A again today.
- What I learned: The model achieved a 90% success rate today (18/20), which is the slightly better than the score of 80% it achieved the last time I tested this model on scenario A on 2026-11-29. I'm thinking the model was already performing well enough that the camera port numbers were previously not swapped. The slight decrease in performance compared to the previous model which achieved a 100% success rate on this scenario is likely just due to small variations in the  workspace setup.
- What's next: I'll test the new model on scenario B again tomorrow. I'm fairly confident that the camera port numbers were swapped when I tested the new model on scenario B previously, which explains why it only achieved a 30% success rate. I think with the correct configuration it should do significantly better.

### 2026-12-08

- What I did: I tested the new model on scenario B again today.
- What I learned: The model achieved an 85% success rate today (17/20). This is significantly better than the 30% success rate achieved the last time I tested the model on this scenario, which I think suggests that, as suspected, the camera port numbers were likely swapped the last time. This is also a significant improvment over the 55% success rate achieved by the previous model on this scenario, which suggests that this new model seems very promising, and may achieve better performance overall.
- What's next: I'll test the new model on scenario D tomorrow.

### 2026-12-09

- What I did: I tested the new model on scenario D today.
- What I learned: The new model achieved an 80% success rate today (16/20). This is actually slightly lower than what the previous model achieved on this scenario, which was 100%. I'm thinking that, as usual, this is likely due to some combination of variations in the workspace and random chance, since in theory this new model should generally be performing as well as or better than the previous model. I'm optimistic, however, about how this new model will perform on scenarios with rotated vials. 
- What's next: I'll test the new model on scenario E tomorrow.

### 2026-12-10

- What I did: I tested the new model on scenario E today.
- What I learned: The new model achieved a 60% success rate today (12/20). This is significantly lower than the 100% success rate achieved from the previous model, which is very counterintuitive considering the new model trained on twice as much data, which included everything the previous model trained on. This is such a drastic decrease in performance I'm thinking maybe it's not entirely due to random variations in the workspace. Perhaps there's some reason why training on additional data would alter the model's behavior. It could be that examples using the randomly generated workspace configurations and their extreme conditions (e.g., significant vial rotations, vials near the edge of the mat, etc.) could have "diluted" the data from the original dataset of 100, meaning the model does slightly worse at the more "traditional" vial-to-rack scenarios. Again, I'm curious how this new model will perform on scenarios with rotated vials.
- What's next: I'll test the new model on scenario F tomorrow.

### 2026-12-11

- What I did: I just tested the new model on the first 10 trials of scenario F today since I was short on time.
- What I learned: The new model achieved a 30% success rate today on the first 10 trials of this scenario (3/10). While I still need to finish evaluating on the remaining 10 trials, this seems like yet another scenario for which the new model performs significantly worse than the previous, which achieved a 45% success rate on this scenario.
- What's next: I'll finish testing the new model on the remaining 10 trials of scenario F tomorrow.

### 2026-12-12

- What I did: I tested the new model on the final 10 trials of scenario F today.
- What I learned: The new model achieved a 0% success rate on the remaining 10 trials of scenario F, for an overall success rate of 15% (3/20). This is significantly worse performance than the 45% success rate the previous model achieved. I'm becoming increasingly convinced that this is a fundamental limitation of the model itself, rather than just due to small variations in the workspace setup.
- What's next: I'll test the model on scenario G tomorrow.

### 2026-12-13

- What I did: I tested the new model on scenario G today.
- What I learned: The new model achieved a 0% success rate on scenario G, which is the the same performance that the previous model achieved. The arm would consistently wander off to the right and then often would try grabbing the edge of the workspace floor, presumably confusing it for a vial. I'm not sure why simply rotating the vial on the mat leads to such a massive decrease in performance, even after intentionally collecting and training on examples that include rotated vials. What's especially strange is the arm did not even attempt to grab the vial today even though it's visible in both of the cameras. I'm wondering if the vial is placed too close to the rack in this scenario and if that could somehow cause some confusion, however I can't imagine why the model would seem to completely fail to recognize the vial because of this.
- What's next: I'll test the model on scenario H tomorrow.

### 2026-12-14

- What I did: I tested the new model on scenario H today.
- What I learned: The model achieved a 70% success rate on scenario H (14/20). This is a drastic improvement over the 15% success rate achieved by the previous model. Despite the somewhat underwhelming results from this new model recently, I think an improvement this significant is evidence that the new model does in fact perform better than the previous, at least on certain scenarios. I'm curious how the average success rate across all trials will compare with that of the previous model.
- What's next: I'll test the new model on scenario I tomorrow.

### 2026-12-15

- What I did: I tested the new model on scenario I today.
- What I learned: The model achieved a 0% success rate on scenario I. This is the same performance achieved by the previous model. It seems 90 degree rotations are especially tricky, even when fine-tuning specifically on many examples of them. The pattern I keep noticing that I find so strange is the model simply wandering off during these scenarios, without making any sort of attempt to grab the vial. Perhaps the issue is that the vial is partially obstructed by the rack when viewed from the external camera, and the model has somehow learned to rely heavily on that camera. An obstructed vial might therefore cause the model to seemingly get confused and wander off. 
- What's next: I'll compare the overall performance of the previous and new models across the 9 scenarios tomorrow.

### 2026-12-16

- What I did: I used the script that I added on 2026-11-19 to read the evaluation results CSV files from testing the previous (again, with corrected camera port numbers) and new GR00T checkpoints on the 9 scenarios and output summaries of the performance, which I converted to the following markdown tables:

  Previous model (finished fine-tuning on 2026-10-30):
  | scenario_id | total_trials | successful_trials | failed_trials | success_rate_pct | avg_duration_s | avg_success_duration_s |
  |-------------|--------------|-------------------|---------------|------------------|----------------|------------------------|
  | A           | 20           | 20                | 0             | 100.0            | 10.55          | 10.55                  |
  | B           | 20           | 11                | 9             | 55.0             | 24.32          | 19.66                  |
  | C           | 20           | 8                 | 12            | 40.0             | 23.58          | 13.9                   |
  | D           | 20           | 20                | 0             | 100.0            | 11.95          | 11.95                  |
  | E           | 20           | 20                | 0             | 100.0            | 10.97          | 10.97                  |
  | F           | 20           | 9                 | 11            | 45.0             | 22.92          | 14.21                  |
  | G           | 20           | 0                 | 20            | 0.0              | 30.03          |                        |
  | H           | 20           | 3                 | 17            | 15.0             | 26.23          | 10.75                  |
  | I           | 20           | 0                 | 20            | 0.0              | 30.04          |                        |

  | total_scenarios | total_trials | successful_trials | failed_trials | success_rate_pct | avg_duration_s | avg_success_duration_s |
  |-----------------|--------------|-------------------|---------------|------------------|----------------|------------------------|
  | 9               | 180          | 91                | 89            | 50.56            | 21.18          | 12.71                  |


  New model (finished fine-tuning on 2026-11-28):
  | scenario_id | total_trials | successful_trials | failed_trials | success_rate_pct | avg_duration_s | avg_success_duration_s |
  |-------------|--------------|-------------------|---------------|------------------|----------------|------------------------|
  | A           | 20           | 18                | 2             | 90.0             | 14.27          | 12.51                  |
  | B           | 20           | 17                | 3             | 85.0             | 19.69          | 17.87                  |
  | C           | 20           | 20                | 0             | 100.0            | 12.69          | 12.69                  |
  | D           | 20           | 16                | 4             | 80.0             | 16.7           | 13.37                  |
  | E           | 20           | 12                | 8             | 60.0             | 19.27          | 12.1                   |
  | F           | 20           | 3                 | 17            | 15.0             | 28.32          | 18.63                  |
  | G           | 20           | 0                 | 20            | 0.0              | 30.04          |                        |
  | H           | 20           | 14                | 6             | 70.0             | 16.22          | 10.31                  |
  | I           | 20           | 0                 | 20            | 0.0              | 30.03          |                        |

  | total_scenarios | total_trials | successful_trials | failed_trials | success_rate_pct | avg_duration_s | avg_success_duration_s |
  |-----------------|--------------|-------------------|---------------|------------------|----------------|------------------------|
  | 9               | 180          | 100               | 80            | 55.56            | 20.8           | 13.42                  |
- What I learned: The previous model actually achieved a slightly higher success rate of 50.56% in the most recent tests, where in the original tests on the 9 scenarios it achieved 43.89%. This improvement is expected, since the camera port numbers were likely swapped for some of the previous scenarios. The new model achieved a 55.56% success rate. This is only a 5% improvement over the success rate of the previous model, despite training on twice as many examples (200 vs. 100). Admittedly this is a bit underwhelming. While it is an improvement, I would say this approach of collecting additional "supplemental" examples of edge cases doesn't scale very well. I'm wondering if these supplemental examples were actually a bit too diverse since they included variations in rotations, horizontal positions, and vertical positions of the vials on the mat, as well as varied positions of vials already in the rack. While I did collect 100 additional examples, perhaps only a small portion of these actually resembled the evaluation scenarios, and therefore the new model achieved only a 5% improvement on those scenarios.
- What's next: I'll decide the next steps for this project tomorrow.

### 2026-12-17

- What I did: I looked into the newer GR00T N1.7 model and the even newer GR00T 2 model, for which the code and weights should apparently be released any day now.
- What I learned: I believe the GR00T N1.7 and especially new GR00T 2 models may achieve meaningfully higher success rates than the GR00T N1.6 model has been achieving on this task. NVIDIA claims some pretty impressive results for the new GR00T 2 model specifically, which significantly outperformed even GR00T N1.7 on some tasks. I have been considering rebuilding some parts of this repository to streamline some things, as well as the training code I've been running on the Brev instance. I'd like to experiment with benchmarking different GPUs and perhaps even distributed training to determine which approach is the fastest, and also which is the most cost-effective.  
- What's next: Since the GR00T 2 model isn't available yet, for now I think I might just investigate the code in this repository more thoroughly to determine which parts are likely salvagable for adapting to a newer GR00T model.

### 2026-12-18

- What I did: I started looking through every file in the "Sim-to-Real-SO-101-Workshop" repository to understand what parts are actually relevant to adapting the code for GR00T N1.7 or even GR00T 2.
- What I learned: A surprisingly small amount of the repository is likely actually relevant. So far it seems like the files and directories that may actually be relevant or useful and that I need to continue reading through are:

  - `Sim-to-Real-SO-101-Workshop-main/docker/real/Dockerfile.blackwell`
  - `Sim-to-Real-SO-101-Workshop-main/docker/real/scripts/so101_control.py`
  - `Sim-to-Real-SO-101-Workshop-main/docker/real/scripts/so101_manual_control.py`
  - `Sim-to-Real-SO-101-Workshop-main/docker/real/scripts/so101_eval.py`
  - `Sim-to-Real-SO-101-Workshop-main/source/sim_to_real_so101/assets/so101.py`
  - `Sim-to-Real-SO-101-Workshop-main/source/sim_to_real_so101/gr00t_client`
  - `Sim-to-Real-SO-101-Workshop-main/source/sim_to_real_so101/mdp`
  - `Sim-to-Real-SO-101-Workshop-main/source/sim_to_real_so101/scripts`
  - `Sim-to-Real-SO-101-Workshop-main/source/sim_to_real_so101/tasks`
  - `Sim-to-Real-SO-101-Workshop-main/source/sim_to_real_so101/utils`

  I'm sure a significant portion of these files and/or directories can for the most part be ignored if my goal is to simply fine-tune GR00T and evaluate it on the arm.
- What's next: I'll continue reading through these files and try to make sense of how they all fit together.

### 2026-12-19

- What I did: I continued looking through the remaining files and directories in the "Sim-to-Real-SO-101-Workshop" repository.
- What I learned: I would say I made some progress at narrowing down which files are likely relevant to my goal, but at the same time I'm starting to realize the complexity of the codebase, and that I'm not going to make sense of it just by trying to hold it all in my memory. I may need to start taking notes and possibly even create some basic diagrams or graphs to help visualize things better. My goal for now is to understand how exactly the `so101_eval.py` script works, as well as how it interacts with the `run_gr00t_server.py` script used to serve the model during evaluation.
- What's next: I'll probably start taking some notes on all of the different relevant files and how they relate to eachother tomorrow.

### 2026-12-20

- What I did: I continued reading through the `so101_eval.py` script to understand how it works.
- What I learned: The important parts of the `so101_eval.py` script actually seem relatively simple. If I understand correctly, the entire evaluation loop for the most part only requires calls to `get_observation()`, `get_action()`, and `send_action()`. Much of the remaining code appears to be for logging for plotting. I'm starting to think adapting this for a newer GR00T model shouldn't be that difficult since this loop essentially only cares about sending observations to a server and somehow receiving some action chunks. I'm not sure how compatible the action chunks produced by a newer GR00T model will be, though.
- What's next: I'll see if I can determine how compatible the GR00T N1.7 and/or GR00T 2 models will likely be with this existing code.

### 2026-12-21

- What I did: I read through some parts of the current GR00T (N1.7) repository to determine if it would be compatible with the current "Sim-to-Real-SO-101-Workshop" repository code.
- What I learned: It looks like the relevant parts of the GR00T repository are actually for the most part unchanged compared to those parts in the specific GR00T N1.6 version that this course was designed around, and should actually be entirely compatible. It seems like NVIDIA might be intentionally keeping this design consistent across GR00T versions to make upgrading simple. I wouldn't be surprised if the new GR00T 2 version will use a similar approach despite being a newer architecture.
- What's next: I may start to scaffold a new, somewhat simplified version of this repository using only the relevant files.

### 2026-12-22

- What I did: I made a copy of the files from the "Sim-to-Real-SO-101-Workshop" repository, removed any redundant files, and modified `Dockerfile.blackwell` to just use the current GR00T (N1.7) repository instead of pinning a specific GR00T N1.6 version.
- What I learned: I realized I've accumulated a lot of random unnecessary test scripts, outputs, etc. Stripping everythng down to the minimum required files leaves something much more manageable.
- What's next: I'll probably try building the `Dockerfile.blackwell` image tomorrow to see if everything actually runs properly, I might test if GR00T N1.7 (no fine-tuning of course) even runs. 

### 2026-12-23

- What I did: I tried resolving some issues with `Dockerfile.blackwell`.
- What I learned: GR00T N1.7 uses slightly different versions of some dependencies, and there will likely have to be some other changes to the build process instead of just modifying `Dockerfile.blackwell`.
- What's next: I'll try to get the `Dockerfile.blackwell` file adapted for GR00T N1.7 tomorrow and build the image. 

### 2026-12-24

- What I did: I tried adapting the `Dockerfile.blackwell` file for GR00T N1.7 and building it.
- What I learned: I made some progress, but I'm still encountering some issues due to mismatches between the workshop repository and current GR00T N1.7 repo.
- What's next: I'll try to resolve these issues and finally get the `Dockerfile.blackwell` image built tomorrow.

### 2026-12-25

- What I did: I was finally able to build `Dockerfile.blackwell` image today.
- What I learned: I was missing some files required to build the image using the newer GR00T N1.7 repository.
- What's next: I'll see if I can actually run the base GR00T N1.7 model with the arm tomorrow.

### 2026-12-26

- What I did: I downloaded the base [nvidia/GR00T-N1.7-3B](https://huggingface.co/nvidia/GR00T-N1.7-3B) model from Hugging Face and tried running the `run_gr00t_server.py` script to test serving the model.
- What I learned: I'm having some issues related to trying to use the SO-101 as the embodiment.
- What's next: I'll try to resolve the embodiment error and get the script running tomorrow.

### 2026-12-27

- What I did: I able to get the `run_gr00t_server.py` script running and serving the GR00T N1.7 model.
- What I learned: I simply passed `--embodiment-tag XDOF` to the `run_gr00t_server.py` script and this at least resolved the error I was having yesterday and allowed me to run the server. I don't know yet if the SO-101 will actually be able to use this in its current state, though.
- What's next: I'll try to run the `so101_eval.py` script tomorrow to see if it's able to actually communicate with this server.

### 2026-12-28

- What I did: Instead of testing the `so101_eval.py` script today, I just read through [the Finetuning Models for the SO100/SO101 Robot](https://github.com/NVIDIA/Isaac-GR00T/tree/main/examples/SO100#finetuning-models-for-the-so100so101-robot) example and [`eval_so100.py`](https://github.com/NVIDIA/Isaac-GR00T/blob/main/gr00t/eval/real_robot/SO100/eval_so100.py) script in the current [Isaac-GR00T](https://github.com/NVIDIA/Isaac-GR00T/tree/main) (N1.7) repository.
- What I learned: The [Closed-Loop Evaluation](https://github.com/NVIDIA/Isaac-GR00T/tree/main/examples/SO100#closed-loop-evaluation) section of the SO100/SO101 example actually does show `--embodiment-tag NEW_EMBODIMENT` being used with the `run_gr00t_server.py` script, however the difference is a fine-tuned `checkpoint-10000` is provided, not just the base GR00T-N1.7-3B model. Passing `--embodiment-tag XDOF` isn't an actual solution then, and I'll need to actually fine-tune a model. I also learned that the `so101_eval.py` script in the workshop repository is almost identical to the current `eval_so100.py` script in the Isaac-GR00T repo. I may be able to just follow the instructions and use the existing code in the SO100/SO101 example without having to modify anything.
- What's next: I'll look into fine-tuning GR00T N1.7 tomorrow.

### 2026-12-29

- What I did: I cloned the Isaac-GR00T repo separately and tried running the `finetune.sh` script from the [Finetuning the Model](https://github.com/NVIDIA/Isaac-GR00T/tree/main/examples/SO100#finetuning-the-model) section of the SO100 example on my own machine, just to test that it works.
- What I learned: I had some issues related to the version of CUDA Toolkit. I have a feeling this will be less of an issue with an older GPU like an H100. 
- What's next: I'll see if I can get this fine-tuning script to run on a cloud GPU instance tomorrow.

### 2026-12-30

- What I did: I did some research to see if there are any cloud providers that have H100 GPUs that are cheaper than Brev, and did some of the initial setup of the GR00T N1.7 fine-tuning environment.
- What I learned: There are various options that provide H100 GPUs for significantly less than Brev. However, there are tradeoffs, like the fact that most of these cheaper options rely on peer-to-peer GPU hosting from strangers rather than from actual data centers, so the security and reliability is somewhat risky. But for a quick fine-tuning run this is almost certainly sufficient. Another caveat with some of the cheapest options is they exclusively accept cryptocurrencies, which is interesting. I think I'll be going with an H100 from [Vast.ai](https://vast.ai/).
- What's next: I'll try to start fine-tuning GR00T N1.7 on my most recent dataset tomorrow.

### 2026-12-31

- What I did: I fine-tuned GR00T N1.7 on my most recent dataset of 200 examples today. 
- What I learned: I essentially had no issues with the H100 instance from Vast.ai despite it being significantly cheaper than what I was paying for the original Brev instance.
- What's next: I'll try to test this new checkpoint on the arm tomorrow. I'm fairly optimistic about how GR00T N1.7 will perform compared to 1.6.

### 2027-01-01

- What I did: I tested the new GR00T N1.7 checkpoint on the arm today.
- What I learned: This model is surprisingly good. It's actually able to pick up horizontal vials fairly reliably, and even vials rotated further than 90 degrees, which is not something it was ever trained on.
- What's next: I'll begin evaluating this new model on the 9 scenarios over the next few days.