# Aim-IK Wiki

<img src="https://github.com/ehsan-mohammadi/Aim-IK/blob/master/Images/Aim-IK-logo.png?raw=true"/>

## How to using Aim-IK in Unity-3D?

Here are the following steps to using Aim-IK in Unity-3D:

- At first, create a new project in Unity-3D.
- Add your `Rigged` model.
- Download [`Aim-IK DLL`](https://github.com/ehsan-mohammadi/Aim-IK/releases/download/Version-2.0-alpha/Aim-IK.dll) or [`Aim-IK Unity Package`](https://github.com/ehsan-mohammadi/Aim-IK/releases/download/Version-2.0-alpha/Aim-IK.unitypackage) file.
  - If you download the `Aim-IK.dll` file, you should make a folder in your Unity `Assets` folder with the name `Plugin`. Then put `Aim-IK.dll` file to it.
  - But if you downloaded `Aim-IK.unitypackage` file, go to Unity. In the `Assets` folder, press right-click and then click on `Import package > Custom Package...`. Then choose `Aim-IK.unitypackage` and click on `Import` button.
- Now, Aim-IK is ready to use!
- Select your model.
- Press `Add Component`. Follow `Scripts > AimIK > Aim IK Behaviour`.
- In the `Aim IK Behaviour` script, you see some properties.
- In the `Head` property, select head rig.
  - **NOTE:** Be aware to don't add head model! You must add head rig.
- In the `Target` property, select the target object.
- Press `Run` and you see the head of the model, look at the target. Cool!
- Another property is `Eye Offset`. You can use this option to set the eye offset to the head model.
- The next property is `Head Limit Rotation`. You can use this property to limit the head rotation in the x, y and z axes between two `Min` and `Max` variables.
- And the last property is `Chest Parts`. It's an array that you can choose other chest parts that you want to look at the target.
  - **NOTE:** Each chest part, has `Part`, `Offset` and `Limit Rotation` (like the head).
  - In the `Part` property, select part rig (Be aware to don't add part model! You must add part rig!).
  - In the `Offset` property, set offset to the part model.
  - In the `Limit Rotation` property, limit the part rotation in 3 x, y and z axes between two `Min` and `Max` variables.

## Using Head Gizmos

`Head Gizmos` using for draw eye line in the editor menu to show the aim direction.

- For using `Head Gizmos`, select the model that you added `Aim IK Behaviour` previously.
- Click on `Add Component`. Follow `Scripts > Head Gizmos`.
- Now, the `Head Gizmos` added successfully!
  - **NOTE:** You can't add `Head Gizmos` without adding `Aim IK Behaviour`.
- In this script, you see some properties.
- If you enable `Show Head Line`, the eye line showing in the editor menu.
- In the `Head Line Color`, you can set the eye line color.

## Using Part Gizmos

`Part Gizmos` using for draw chest line in the editor menu to show the aim direction.

- For using `Part Gizmos`, select the model that you added `Aim IK Behaviour` previously.
- Click on `Add Component`. Follow `Scripts > Part Gizmos`.
  - **NOTE:** You can't add `Part Gizmos` without adding `Aim IK Behaviour`.
- In this script, you see some properties.
- In the `Part`, you need to add the part rig.
  - **NOTE:** Be aware to don't add part model! You must add part rig!
  - **NOTE:** You must select the part rig that exists in the `Chest Parts` of `Aim IK Behaviour` script.
- If you enable `Show Part Line`, the chest part line showing in the editor menu.
- In the `Part Line Color`, you can set the chest part line color.