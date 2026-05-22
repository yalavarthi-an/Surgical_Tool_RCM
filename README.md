# Surgical_Tool_RCM

**3-DOF Parallel RCM Surgical Forceps Wrist — CAD replica and kinematic study.**

A SolidWorks reconstruction and full kinematic analysis of a back-drivable, parallel-actuated robotic forceps wrist designed for minimally invasive surgery. Built as Project 1 for Northeastern University's **ME5250 — Mechanisms and Robotic Manipulation (Fall 2025)**.

---

## Inspiration and Source Paper

This project is a CAD replica and kinematic study **directly inspired by**:

> **Bazman, M., Yilmaz, N., & Tumerdem, U. (2016).** *"Dexterous and Back-Drivable Parallel Robotic Forceps Wrist for Robotic Surgery."* IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), Daejeon, Korea.
>
> IEEE Xplore: <https://ieeexplore.ieee.org/document/7759304>

All credit for the **original mechanism architecture, kinematic decomposition, workspace characterization, and singularity analysis** belongs to Bazman, Yilmaz, and Tumerdem. This repository contains:

1. My **independent CAD replica** of their 3-RSR + 3-PRR parallel wrist in SolidWorks 2023.
2. An **educational write-up** (this README) reproducing the mobility analysis, forward-kinematics chain, and workspace bounds for coursework purposes.
3. **Motion-study videos** I produced from the CAD assembly to visualize the mechanism through its full range of motion.

The PDF of the original IEEE paper is **not redistributed** in this repository, per IEEE copyright policy. Please access the paper through the IEEE Xplore link above.

---

## CAD Overview

<p align="center">
  <img src="images/full-assembly.png" alt="Full SolidWorks assembly of the 3-DOF parallel RCM forceps wrist" width="320">
</p>

<p align="center">
  <em>Figure 1 &mdash; Complete SolidWorks assembly: cylindrical instrument shaft (bottom), three prismatic actuator rods rising vertically, the 3-RSR parallel wrist at the top, and the surgical-tool axis projecting upward through the moving platform.</em>
</p>

---

## Final Assembly — Motion Study Video

<video src="CAD_Design/final-assembly.mp4" controls width="720">
  Your browser does not support inline video playback. Download it
  <a href="CAD_Design/final-assembly.mp4">here</a>.
</video>

If the embedded player does not render on your client, the videos are also available as direct downloads:

- Primary demo (longest): [`CAD_Design/final-assembly.mp4`](CAD_Design/final-assembly.mp4)
- Short clip A: [`CAD_Design/Final%20Assembly.mp4`](CAD_Design/Final%20Assembly.mp4)
- Short clip B: [`CAD_Design/Final%20Assembly1.mp4`](CAD_Design/Final%20Assembly1.mp4)

---

## 1. Introduction

I selected **RCM (Remote Center of Motion) mechanisms** as the starting point for this project, motivated by their elegant solution to a critical surgical-robotics challenge: how to achieve precise angular manipulation of a surgical tool while maintaining a fixed point of rotation (the trocar) that passes through the patient's tissue. My goal was to study an advanced parallel RCM design that not only constrains the tool to rotate about a remote point but also decouples the rotational and translational degrees of freedom through parallel actuator chains.

After surveying the literature, I chose to study and replicate the **3-DOF Parallel Robotic Forceps Wrist** of Bazman, Yilmaz, and Tumerdem (2016). This design particularly interested me because it differs fundamentally from cable-driven surgical robots (such as the da Vinci EndoWrist) by using **rigid-link transmission**, which eliminates cable slack and friction while enabling full **back-drivability** — a feature that allows force sensing without dedicated sensors. The mechanism's ability to achieve ±90° rotations in both pitch and yaw *simultaneously*, while fitting through an 18 mm surgical trocar, demonstrates superior workspace and compactness compared to existing systems.

---

## 2. Architecture and Configuration

The mechanism consists of **three identical serial kinematic chains**, each following an **RSR topology (Revolute — Spherical — Revolute)**, arranged symmetrically around a central vertical axis at 120° intervals.

**Key features:**

- **Joint arrangement.** Each chain begins with a revolute joint actuated by a linear motor (via a **PRR** stage — Prismatic + Revolute + Revolute), passes through a central spherical joint, and terminates in a second revolute joint that connects to the upper moving platform.
- **Platform geometry.** The lower (base) platform houses three motor mounts and revolute pivot points. The upper platform is the surgical-tool interface where pitch, yaw, and radial translation occur.
- **Spherical joints.** Located at the mechanism's center, these provide 3 DOF per chain while maintaining the 120° symmetry.

<p align="center">
  <img src="images/rsr-chain.png" alt="Close-up of one RSR chain showing the upper revolute joint, upper link, central spherical-joint body, and lower revolute joint" width="320">
</p>

<p align="center">
  <em>Figure 2 &mdash; Close-up of a single <strong>R&ndash;S&ndash;R</strong> serial chain. From top to bottom: the upper revolute joint at the moving platform, the upper revolute link, the central spherical-joint body (3 DOF), and the lower revolute joint anchored to the actuated PRR stage. Three of these chains, spaced 120&deg; apart, form the parallel wrist.</em>
</p>

The CAD assembly accurately represents the working mechanism with full degrees of freedom. I verified that each link can articulate through its complete range without self-intersection or interference.

<p align="center">
  <img src="images/prr-actuator.png" alt="Side view of one prismatic actuator rod with the upper revolute link attached at the top" width="240">
</p>

<p align="center">
  <em>Figure 3 &mdash; Side view of one <strong>PRR</strong> linear-actuator stage: the prismatic push&ndash;pull rod (the <strong>P</strong>) routed through the instrument shaft, terminating in a revolute joint (the first <strong>R</strong>) that drives the lower link of its corresponding RSR chain. This is what makes extra-corporal actuation possible across the trocar.</em>
</p>

---

## 3. Mobility and DOF Analysis

The DOF of the whole mechanism is verified using **Spatial Grübler's formula**:

```
M = 6 · (N − 1 − J) + Σ fᵢ
```

Where, for this mechanism:

- **Links (N) = 14** — ground platform, moving base, 3 prismatic links, 3 upper links, 3 spherical-joint bodies, 3 lower links.
- **Joints (J) = 18** — 3 spherical, 3 prismatic, 3 lower rotary, 3 middle rotary, 3 upper rotary.
- **Σ fᵢ = 33** — sum of joint freedoms (spherical = 3 each, prismatic = 1 each, revolute = 1 each).

Plugging in:

```
M = 6 · (14 − 1 − 18) + 33  =  6 · (−5) + 33  =  3 DOF
```

This confirms exactly **three independent actuator inputs** are required, matching the three linear motors. The three degrees of freedom decompose as:

- **2 rotational** — pitch (α) and yaw (β) about orthogonal axes.
- **1 translational** — radial / thrust displacement (r) along the tool axis.

This aligns perfectly with surgical requirements: a surgeon needs to angulate the instrument and insert / retract it, with roll constrained by the trocar itself.

---

## 4. Workspace and Range of Motion

Through CAD modeling and kinematic analysis, the operational workspace is:

- **Pitch (α): ±90°** — flexion / extension about the lateral axis.
- **Yaw (β): ±90°** — radial / ulnar deviation about the tool axis.
- **Thrust (r): 17 mm** — forward / backward insertion distance.
- **Simultaneous rotations** — full ±90° in *both* α and β, which is the key advantage over serial wrist mechanisms.

The workspace notably **exceeds the human wrist** (typically 70–80° flexion and 80° radial deviation), enabling access to difficult anatomical regions. The ability to achieve full ±90° simultaneously in both rotational axes is unique to this parallel design.

---

## 5. Kinematic Analysis

The **forward kinematics** problem solves for the end-effector pose (α, β, r) given the three actuator positions (L₁, L₂, L₃). Following the paper's approach, I decomposed this into three sequential stages.

### Stage 1 — Lᵢ → θᵢ (basal revolute angles)

Loop-closure equations on each PRR plane:

```
Lᵢ · cos(φ_Li) = G · cos(φ_G) + R · cos(φ_Ri)
Lᵢ · sin(φ_Li) = G · sin(φ_G) + R · sin(φ_Ri)
```

where Lᵢ is the prismatic-link displacement, φ_Li the rod angle, G the ground-link length, φ_G a reference angle, R the upper-arm length, and φ_Ri the upper-arm angle. Solving for the basal revolute angles:

```
φ_Ri = φ₀ + θᵢ
φ_Ri = arctan2( Lᵢ·sin(φ_Li) − G·sin(φ_G) ,  Lᵢ·cos(φ_Li) − G·cos(φ_G) ) − φ₀
```

### Stage 2 — θᵢ → (n, r)

Given the three basal angles, compute the Cartesian positions of the three spherical-joint attachment points on the upper platform. The **unit normal vector** to the upper platform is obtained via the cross product of two edge vectors of the platform triangle.

This normal vector encodes the tool's orientation relative to the base.

### Stage 3 — (n, r) → (α, β, r)

The final transformation is constructed using **Denavit–Hartenberg parameters**. The components of the normal vector directly map to surgeon-meaningful angles α and β.

This complete forward-kinematics chain validates the CAD model: inputting arbitrary motor displacements yields consistent tool orientations and positions.

---

## 6. Singularity Analysis

Singularities (where the Jacobian becomes rank-deficient) are identified by analyzing det(J). Singularities occur when det(J) ≈ 0.

- **Boundary singularity** at θᵢ = 90° for all i = 1, 2, 3, corresponding to maximum link extension. This occurs at the workspace boundary, **not** in the operational interior.
- **Interior conditioning** — det(J) remains well-conditioned throughout the useful workspace, confirming that no interior singularities compromise surgical maneuvers.
- **Simulation-only singularity** — when the three spherical-joint attachment points become coplanar, the platform-normal cross-product calculation degenerates and produces gimbal-lock-like behavior in CAD simulations. This occurs near neutral orientation (α ≈ 0°, β ≈ 0°) and is **purely computational** — the physical mechanism operates smoothly through this region.

---

## 7. Design Improvements

Beyond the original paper, four extensions I would pursue:

1. **Reduce diameter further** — miniaturize to 12–14 mm to fit through smaller trocars and reduce surgical trauma.
2. **Add wrist roll (4th DOF)** — incorporate a motorized roll joint to achieve full 4-DOF wrist capability matching human wrist + instrument rotation.
3. **Scale workspace** — increase thrust travel to 25–30 mm for deeper surgical access while maintaining the compact diameter.
4. **Modular end-effector interface** — design a quick-disconnect interface allowing rapid tool swaps (forceps, scissors, needle driver) without recalibration.

---

## 8. CAD File Guide

All SolidWorks files live in [`CAD_Design/`](CAD_Design/). Open [`CAD_Design/Final Assembly.SLDASM`](CAD_Design/Final%20Assembly.SLDASM) in **SolidWorks 2023 or newer** to load the complete mechanism.

| File | Role in the mechanism |
| --- | --- |
| `Base.SLDPRT` / `Solid Base.SLDPRT` | Ground platform with three motor mounts spaced at 120°. |
| `Prismatic Joint.SLDPRT` | Linear-motor rod — the **P** in each PRR actuation stage. |
| `Revolve Leg.SLDPRT` | Lower revolute link of each RSR chain. |
| `Revolve Hand.SLDPRT` | Upper revolute link of each RSR chain. |
| `Double Revolute.SLDPRT` | Central spherical-joint body for each chain. |
| `Moving Base.SLDPRT` | Upper moving platform — the surgical-tool interface. |
| `Final Assembly.SLDASM` | Complete mechanism: 14 links, 18 joints, 3 DOF. |
| `final-assembly.mp4`, `Final Assembly.mp4`, `Final Assembly1.mp4` | SolidWorks Motion Study recordings. |

---

## 9. Conclusion

Through detailed mobility analysis, CAD modeling, and kinematic solution, I have verified that this 3-DOF parallel RCM mechanism represents a significant advancement in minimally invasive surgical robotics. The **rigid-link architecture**, **parallel kinematics**, and **back-drivability** provide a compelling alternative to cable-driven systems. The mechanism's workspace exceeds human capability while maintaining excellent dexterity throughout the operational envelope, with singularities safely confined to the workspace boundary.

This project deepened my understanding of spatial parallel mechanisms, the importance of architectural choices (rigid vs. cable transmission), and the mathematical elegance of kinematic analysis in enabling complex surgical tasks.

---

## References

1. **Bazman, M., Yilmaz, N., & Tumerdem, U. (2016).** *Dexterous and Back-Drivable Parallel Robotic Forceps Wrist for Robotic Surgery.* IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS). <https://ieeexplore.ieee.org/document/7759304>
2. **Merlet, J. P. (2006).** *Jacobian, Manipulability, Condition Number, and Accuracy of Parallel Robots.* Journal of Mechanical Design, 128(1), 199–206.
3. **Whitney, D. E. (2004).** *Mechanical Assemblies: Their Design, Manufacture, and Role in Product Development.* Oxford University Press.

---

## License and Attribution

This repository is shared for **educational purposes** as coursework for Northeastern University's ME5250 (Fall 2025).

- The **original mechanism design, kinematic decomposition, and singularity analysis** are the intellectual property of Bazman, Yilmaz, and Tumerdem, and IEEE. Please cite the original paper if you build on this work.
- The **CAD replica, write-up, and motion-study videos** in this repository are my own independent re-implementation, produced for coursework.

Author: **Anish Yalavarthi** — Northeastern University.
