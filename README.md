# schamberg
# Research Paper 1: Continuous Action Deep Reinforcement Learning for Propofol Dosing During General Anesthesia

## 1. Paper Information

- **Title:** Continuous Action Deep Reinforcement Learning for Propofol Dosing During General Anesthesia
- **Authors:** Gabriel Schamberg, Marcus Badgeley, Benyamin Meschede-Krasa, Ohyoon Kwon, Emery N. Brown.
- **Year:** 2022
- **Journal:** Artificial Intelligence in Medicine, Volume 123.
- **DOI:** https://doi.org/10.1016/j.artmed.2021.102227
- **Main Topic:** Deep Reinforcement Learning for automated Propofol dosing during general anesthesia.

## 2. Problem Statement

The study addresses the challenge of accurately controlling a patient's Level of Unconsciousness (LoU) during general anesthesia.

Anesthesiologists must balance two important objectives:

- Maintaining sufficient anesthesia to prevent intraoperative awareness.
- Avoiding excessive Propofol administration, which may cause serious adverse effects.

Traditional control approaches, such as PID controllers, may have limitations when dealing with nonlinear patient responses and interpatient variability.

**Main Objective:** Develop an automated anesthesia dosing controller capable of maintaining the desired level of unconsciousness while adapting to patient variability and minimizing unnecessary drug administration.

## 3. System Architecture

The proposed system uses a Deep Reinforcement Learning framework formulated as a Partially Observable Markov Decision Process (POMDP).

The system consists of three main components:

### A. Patient Environment Model

The simulated patient environment consists of:

- **Pharmacokinetic (PK) Model:** Simulates Propofol distribution throughout the body.
- **Pharmacodynamic (PD) Model:** Represents the relationship between drug concentration at the effect site and the patient's level of unconsciousness.
- **Link Model:** Represents drug transfer from plasma to the effect site.

A three-compartment PK model based on the Schnider model is used.

### B. Reinforcement Learning Agent

The proposed agent follows an Actor-Critic architecture:

- **Actor (Policy Network):** Determines the appropriate continuous Propofol infusion rate.
- **Critic (Value Network):** Estimates the expected value of the current state.

The neural network uses a fully connected architecture with one shared hidden layer containing 128 neurons and ReLU activation.

It produces three outputs:

1. Mean Dose.
2. Uncertainty.
3. Value Estimate.

### C. Patient Monitoring

The system uses the Patient State Index (PSI) as a measure of the patient's level of unconsciousness.

The typical recommended PSI target range during surgery is 25–50.

## 4. Controller and Training Method

**Controller:** Continuous-Action Deep Reinforcement Learning Controller based on Advantage Actor-Critic (A2C).

Unlike discrete-action approaches, the proposed controller generates continuous-valued dosing actions.

### Observation State

The agent receives four main observation features:

| Feature | Description |
|---|---|
| LoU Error | Difference between measured and target unconsciousness |
| Effect-site Concentration Prediction | Predicted change in Propofol concentration at the effect site |
| LoU Change | Change in the measured level of unconsciousness |
| LoU Target | Desired level of unconsciousness |

### Training Strategy

1. Construct a simulated patient environment using PK/PD models.
2. Randomize patient demographics and PK/PD parameters.
3. Provide the observation state to the RL agent.
4. Generate a continuous Propofol dosing action.
5. Simulate the patient's response.
6. Calculate the reward based on control error and drug administration.
7. Update the Actor and Critic using A2C.
8. Repeat the process until the learned policy converges.

### Reward Function Configurations

Three reward configurations were evaluated:

- **No Penalty:** Penalizes control error without additional dosing penalties.
- **Dose Penalty:** Penalizes the amount of Propofol administered to encourage lower drug consumption.
- **Overdose Penalty:** Adds an additional penalty when the patient's unconsciousness level exceeds the target in the deeper-anesthesia direction.

### Training Parameters

| Parameter | Value |
|---|---:|
| Algorithm | A2C |
| Episodes per Batch | 20 |
| Episode Length | 600 steps |
| Maximum Batches | 10,000 |
| Learning Rate | 0.0005 |
| Discount Factor | 0.9 |
| Hidden Layer | 128 neurons |
| Activation | ReLU |

### PID Baseline

The RL controller was compared against a PID controller tuned using the Ziegler–Nichols method.

- Kp = 9
- Ki = 0.9
- Kd = 22.5

## 5. Testing Methodology

The researchers used two evaluation approaches.

### A. Simulation Testing

- 1,000 simulated anesthesia cases.
- Randomized patient demographics.
- Randomized PK/PD parameters.
- Randomized target unconsciousness levels.
- Comparison between three RL reward configurations and a PID controller.

**Evaluation Metrics:**
- Median Absolute Performance Error (MAPE).
- Median Performance Error (MPE).
- Total Propofol dosage.

Paired t-tests were used for statistical comparisons.

### B. Retrospective Clinical Testing

The trained agent was evaluated using nine retrospective general anesthesia cases collected at Massachusetts General Hospital.

The agent operated in advisory mode:

- Received recorded patient PSI measurements.
- Used previous anesthesiologist dosing actions.
- Estimated drug concentrations using its internal PK model.
- Generated dosing recommendations.
- Compared its recommendations with the doses administered by anesthesiologists.

**Important:** The agent did not administer medication to actual patients. This was retrospective evaluation, not a prospective clinical trial.

### Testing Parameters

- Simulation time step: 5 seconds.
- Maximum Propofol infusion rate: 1.67 mg/s.
- Original clinical PSI measurements were recorded at one-minute intervals and interpolated to five-second intervals.

## 6. Results and Performance

### A. Simulation Results

All three RL models achieved lower median MAPE than the PID controller.

| Controller | Median MAPE |
|---|---:|
| Deep RL Agent | 1.9% ± 1.8 |
| PID Controller | 3.1% ± 1.1 |

The Dose Penalty Model achieved the best overall performance across simulated patient demographics, with a median performance error of 1.1% ± 0.5.

### B. Total Propofol Dosage

Median total Propofol doses across 1,000 simulated episodes:

| Controller | Median Total Dose |
|---|---:|
| Overdose Penalty | 2400 mg |
| Dose Penalty | 2402 mg |
| No Penalty | 2428 mg |
| PID | 2446 mg |

The penalized RL models used less Propofol than the PID baseline.

### C. Retrospective Clinical Results

The Dose Penalty Model generated recommendations that became comparable to anesthesiologists' maintenance doses within approximately 30–60 minutes.

However, the agent recommended higher doses immediately following bolus administration.

### D. Model Interpretability

The researchers used SHAP (SHapley Additive exPlanations) to understand the agent's decisions.

The most influential observations were:

1. LoU Error.
2. Predicted Effect-site Concentration.
3. LoU Change.
4. LoU Target.

This provided insight into how the agent determined its dosing decisions.

## 7. Limitations and Future Improvements

The paper identifies several limitations:

1. **Limited Clinical Evaluation:** Only nine retrospective anesthesia cases were evaluated. Larger clinical datasets are required.

2. **Bolus Dosing Limitation:** The internal PK model does not accurately capture drug concentrations immediately following large bolus doses.

3. **Inaccurate LoU Measurements:** Incorrect patient-state measurements can lead to inappropriate dosing recommendations.

4. **Unclear Target LoU:** The true target level of unconsciousness may not always be identifiable from retrospective clinical data.

5. **Dose Adjustment Smoothness:** Frequent dose changes may be undesirable due to hardware limitations or noisy measurements.

6. **Lack of On-Policy Clinical Evaluation:** The agent was not allowed to administer medication to actual patients. Further controlled evaluation is required to establish clinical viability.

### Suggested Future Improvements

The authors suggest:
- Adding the previous dose to the observation vector.
- Introducing a penalty for large changes between consecutive doses.
- Evaluating the model on a larger number of clinical cases.
- Conducting controlled on-policy evaluation.

## 8. Relevance to Our Project

### Main Idea to Adopt

**Patient-Adaptive Continuous Reinforcement Learning Controller**

The main contribution of this research is the use of Deep Reinforcement Learning to generate continuous dosing decisions while learning from simulated patients with randomized physiological and pharmacological parameters.

### How We Can Benefit

- Use Reinforcement Learning to improve controller adaptability.
- Introduce randomized patient parameters during training.
- Evaluate controller performance across different patient models.
- Design reward functions to balance control accuracy and drug consumption.
- Compare RL performance against a PID baseline.
- Use SHAP to interpret the learned controller's decisions.

### Connection to Our Project

Instead of designing a controller around one fixed patient model, we can investigate how randomized patient parameters during training and testing can improve robustness to interpatient variability.

The paper provides a useful reference for the RL architecture, patient simulation strategy, reward design, and controller evaluation methodology.

**Note:** The research focuses specifically on Propofol dosing. Its architecture and training methodology can inform our project, but its clinical dosing parameters should not be transferred directly without appropriate validation.

## 9. Reference

Schamberg, G., Badgeley, M., Meschede-Krasa, B., Kwon, O., & Brown, E. N. (2022). Continuous action deep reinforcement learning for propofol dosing during general anesthesia. *Artificial Intelligence in Medicine, 123*, 102227.

https://doi.org/10.1016/j.artmed.2021.102227
