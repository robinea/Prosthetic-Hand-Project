# Overall Engineering Analysis of an e-NABLE Prosthetic Hand

## 1. Introduction

This report brings together the findings from the digital inspection of 21 STL components belonging to a publicly available e-NABLE prosthetic hand design.

The objective is to understand the geometry of the individual parts, examine their possible mechanical roles, and develop an overall interpretation of how the components may contribute to the structure, articulation, and actuation of the prosthetic hand.

The analysis is based on individual STL models and screenshots captured from different viewing angles. It is an independent digital engineering study, not a reconstruction or verification of the original complete assembly.

## 2. Structural Components

### Palm (`palm.stl`)

The palm has a curved, trough-like body with flanged tabs, stepped features, and several openings. Its geometry suggests that it serves as a central structural component connecting different regions of the hand.

Its curved body may provide a supporting foundation for the finger and thumb mechanisms. The exact functions of its individual openings and projections remain subject to assembly-level verification.

### Palm Mesh (`palm_mesh.stl`)

This component has a thin, plate-like geometry with a scalloped perimeter and multiple openings along its edges.

Its shape suggests a supporting or attachment-related role. Its precise relationship with the main palm cannot be confirmed from the individual model.

### Gauntlet (`gauntlet.stl`)

The gauntlet has a tapered plate-like profile, elongated side slots, rectangular openings, and a curved lower recess.

These features suggest a structural support or attachment interface associated with the forearm region. The exact attachment arrangement has not been verified.

## 3. Finger and Thumb Articulation

### Finger Phalanx (`finger_phalanx.stl`)

The finger phalanx has a contoured body, circular end openings, and visible grooves and lip features.

Its geometry is consistent with an articulated finger link. The end openings may provide pivot interfaces for connecting adjacent finger components.

### Thumb Phalanx (`thumb_phalanx.stl`)

The thumb phalanx has a compact contoured shape with two bored ends, grooved side extensions, a curved bridge, and a raised lip.

These features suggest a link designed to participate in thumb articulation. Its geometry differs from the finger phalanx, indicating that the thumb may require a distinct linkage arrangement.

### Fingertip Components

The collection contains three fingertip models:

- `fingertip_short.stl`
- `fingertip_long.stl`
- `fingertip_thumb.stl`

They share a clevis-like proximal profile, recessed middle sections, and rounded tapered ends.

The different lengths and the broader thumb variant suggest that the components are intended for different finger positions or geometric requirements. Their forked ends may provide pivot interfaces, while the rounded ends may form the terminal contact surfaces.

## 4. Knuckle and Linkage Components

The following components were examined together:

- `thumb_knuckle.stl`
- `pin_short_knuckle.stl`
- `pin_long_knuckle.stl`

Their geometries show similar pin-like forms with shoulders and slotted or shaped engagement features. The long and short pin variants differ in shaft length.

These components may contribute to joint positioning and retention within the finger or thumb linkage system. Their exact assignments and interchangeability have not been established.

### Whippletree (`whippletree.stl`)

The whippletree has a broad, arched profile with rounded ends and a central opening containing a V-shaped projection.

Its geometry is consistent with a force-distributing linkage. In a tendon-driven mechanism, a whippletree-style element may help distribute tension across multiple branches. However, the exact pivot and attachment arrangement remains unverified.

## 5. Actuation and Tension-Management Components

### Gripper Box (`gripper_box.stl`)

The gripper box has a rectangular body, a stepped lower projection, and multiple circular openings.

Its geometry suggests a possible mounting, alignment, or guiding function within the actuation mechanism. Whether it acts as a housing or a structural bracket cannot be confirmed from the available views.

### Thumb Tensioner (`tensioner_thumb.stl`)

This component has a compact contoured profile and an elongated side feature with a circular opening and adjacent groove.

Its geometry and name suggest a possible role in guiding, anchoring, or positioning a thumb actuation line. The exact tensioning mechanism has not been established.

### Possible System-Level Relationship

The whippletree, gripper box, and thumb tensioner represent different geometric approaches to linkage, positioning, and potential force management.

Together, they may contribute to the distribution and control of actuation forces. Their precise mechanical interaction cannot be confirmed without a verified assembly model.

## 6. Connection and Retention Components

Six components were examined in this category.

### Thumb Pin (`pin_thumb.stl`)

An elongated, shouldered pin with a slotted upper end and flared lips. It may provide a joint or retention interface in the thumb mechanism.

### Fingertip Pin (`pin_fingertip.stl`)

A slotted, shouldered pin with a stepped base. It may provide a locating or pivot interface near a fingertip joint.

### Wrist Pin Cap (`pin_cap_wrist.stl`)

A low-profile circular component with a central opening. It may serve as a cap, spacer, or retaining element around a wrist interface.

### Wrist Pin (`pin_wrist.stl`)

A shouldered shaft with a slotted upper end. It may provide a pivot or locating connection in the wrist region.

### Retention Clip (`retention_clip.stl`)

A U-shaped component with projecting arms and a central ridge. Its geometry suggests a possible locking or retaining function that restricts unwanted displacement.

### Swivel Pin (`swivel_pin.stl`)

A compound geometry consisting of a rectangular base and an offset cylindrical projection. It may provide a pivoting, swiveling, or locating interface.

### Comparative Interpretation

The thumb, fingertip, and wrist pins share similar slotted and shouldered geometries, suggesting related approaches to positioning and retention.

The wrist cap and retention clip have broader profiles that may support the positioning or retention of other components. The swivel pin differs through its cylindrical projection and may provide a distinct pivot interface.

These functions remain interpretations. Similar-looking components should not be assumed to be interchangeable without dimensional and mating-geometry verification.

## 7. Auxiliary Component

### Finger-Grip Mould (`mould_for_finger_grips.stl`)

This model has an elongated D-shaped profile and a circular surface feature.

Its filename and geometry suggest that it is an auxiliary forming or shaping accessory associated with the finger-grip elements rather than a structural component of the assembled prosthetic hand.

The available views do not reveal a clear finger-shaped cavity, so its precise function remains uncertain.

## ## 8. Overall Mechanical Interpretation

The examined components can be understood as several interconnected mechanical groups. The palm, palm mesh, and gauntlet appear to form the main structural support, helping position and support the hand assembly. The finger phalanx, thumb phalanx, and fingertip components represent the articulated elements that form the fingers and thumb.

The knuckle components and whippletree may provide joint interfaces and mechanisms for distributing movement or force. The gripper box and thumb tensioner appear to serve actuation-related roles, potentially guiding or positioning elements involved in finger and thumb movement. Pins, the wrist cap, retention clip, and swivel pin appear to provide connection, positioning, pivoting, or retention functions. The finger-grip mould represents an auxiliary component that may support the shaping of finger-grip elements.

At the system level, the design appears to combine a central supporting structure with articulated finger and thumb components, connection hardware, and actuation-related elements. Together, these components suggest a mechanical arrangement intended to support hand movement and gripping functions.

These interpretations are based on the visible STL geometries. The exact force paths, joint constraints, component compatibility, and complete assembly relationships have not been verified.
## 9. Engineering Observations

Several recurring design characteristics were identified across the STL collection:

1. **Repeated connection geometry:** Multiple components use circular openings, shafts, and shoulders that suggest pivoting or locating interfaces.
2. **Articulation features:** The finger and thumb components have distinct contoured profiles and end features that suggest linked movement.
3. **Retention features:** Slots, lips, shoulders, and clips appear in several components and may help control relative positioning.
4. **Force-management geometry:** The whippletree and thumb tensioner suggest mechanisms related to force distribution and tendon positioning.
5. **Region-specific design:** The different pin and phalanx variants suggest that some components are designed for particular locations rather than universal use.

These observations provide a basis for understanding the design's mechanical organization without assuming that every proposed function has been confirmed.

## 10. Limitations

This project is limited to digital inspection and geometric interpretation.

The following were not established:

- Exact dimensions and dimensional tolerances for all components.
- Verified mating relationships between individual parts.
- Internal geometry not visible in the available views.
- Exact material properties.
- Confirmed joint axes and degrees of freedom.
- Complete assembly-level force paths.
- Motion simulation or physical performance.

Consequently, proposed mechanical functions and system-level relationships should be treated as engineering interpretations rather than verified specifications.

## 11. Conclusion

The digital analysis of the 21 STL models reveals a collection of components with distinct geometric features and possible mechanical roles.

The structural components provide a likely foundation for the hand, while the phalanges, fingertips, and knuckle elements suggest an articulated finger and thumb system. The pins and retention features appear to support positioning and connection, while the whippletree, gripper box, and thumb tensioner suggest additional linkage and actuation-related functions.

The project demonstrates how digital mesh inspection, geometric observation, and engineering interpretation can be used to study an existing mechanical design. It provides an organized technical record of the components while clearly distinguishing visible evidence from unverified functional assumptions.
