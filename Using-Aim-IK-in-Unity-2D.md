# Aim-IK Wiki

<img src="https://github.com/ehsan-mohammadi/Aim-IK/blob/master/Images/Aim-IK-logo.png?raw=true"/>

## How to using Aim-IK in Unity-2D?

Here are the following steps to using Aim-IK in Unity-2D:

- At first, create a new project in Unity.
- Add your `Rigged` 2D model (Or sprite).
- Download [`Aim-IK DLL`](https://github.com/ehsan-mohammadi/Aim-IK/releases/download/Version-2.0-alpha/Aim-IK.dll) or [`Aim-IK Unity Package`](https://github.com/ehsan-mohammadi/Aim-IK/releases/download/Version-2.0-alpha/Aim-IK.unitypackage) file.
  - If you download the `Aim-IK.dll` file, you should make a folder in your Unity `Assets` folder with the name `Plugin`. Then put `Aim-IK.dll` file to it.
- But if you downloaded `Aim-IK.unitypackage` file, go to Unity. In the `Assets` folder, press right-click and then click on `Import package > Custom Package...`. Then choose `Aim-IK.unitypackage` and click on `Import` button.
- Now, Aim-IK is ready to use!
- Select your character.
- Press `Add Component`. Follow `Scripts > AimIK > Aim IK Behaviour 2D`.
- In the `Aim IK Behaviour 2D` script, you see some properties.
- In the `Head` property, select head rig (Or sprite).
- In the `Target` property, select the target object.
- Press `Run` and you see the head of the character, look at the target. Cool!
- Another property is `Eye Offset`. You can use this option to set the eye offset to the head character.
- The next property is `Head Limit Rotation`. You can use this property to limit the head rotation in the z axis between two `Min` and `Max` variables.
- And the last property is `Chest Parts`. It's an array that you can choose other chest parts that you want to look at the target.
  - In the `Part` property, select part rig (Or sprite).
  - In the `Offset` property, set offset to the part.
  - In the `Limit Rotation` property, limit the part rotation in the z axis between two `Min` and `Max` variables.

## Using Head Gizmos 2D

`Head Gizmos 2D` using for draw eye line in the editor menu to show the aim direction.

- For using `Head Gizmos 2D`, select the 2D character that you added `Aim IK Behaviour 2D` previously.
- Click on `Add Component`. Follow `Scripts > Head Gizmos 2D`.
- Now, the `Head Gizmos 2D` added successfully!
  - **NOTE:** You can't add `Head Gizmos 2D` without adding `Aim IK Behaviour 2D`.
- In this script, you see some properties.
- If you enable `Show Head Line`, the eye line showing in the editor menu.
- In the `Head Line Color`, you can set the eye line color.

## Using Part Gizmos 2D

`Part Gizmos 2D` using for draw chest line in the editor menu to show the aim direction.

- For using `Part Gizmos 2D`, select the 2D character that you added `Aim IK Behaviour 2D` previously.
- Click on `Add Component`. Follow `Scripts > Part Gizmos 2D`.
  - **NOTE:** You can't add `Part Gizmos 2D` without adding `Aim IK Behaviour 2D`.
- In this script, you see some properties.
- In the `Part`, you need to add the part rig (Or sprite).
  - **NOTE:** You must select the part that exists in the `Chest Parts` of `Aim IK Behaviour 2D` script.
- If you enable `Show Part Line`, the chest part line showing in the editor menu.
- In the `Part Line Color`, you can set the chest part line color.