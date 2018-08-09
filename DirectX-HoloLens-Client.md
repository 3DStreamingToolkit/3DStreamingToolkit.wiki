## Hologram stability
To achieve stable holograms, HoloLens performs a sophisticated hardware-assisted holographic stabilization technique. This is largely automatic and has to do with motion and change of the point of view (CameraPose) as the scene animates and the user moves their head. A single plane, called the stabilization plane, is chosen to maximize this stabilization. While all holograms in the scene receive some stabilization, holograms in the stabilization plane receive the maximum hardware stabilization. More info about it [here](https://docs.microsoft.com/en-us/windows/mixed-reality/hologram-stability).

## Swap chain and Present
With Windows Mixed Reality, the system controls the swap chain. The system then manages presenting frames to each holographic camera to ensure a high quality user experience. It also provides a viewport update each frame, for each camera, to optimize aspects of the system such as image stabilization or Mixed Reality Capture. So, a holographic app using DirectX doesn't call `Present` on a DXGI swap chain. Instead, you use the [HolographicFrame](https://docs.microsoft.com/en-us/uwp/api/Windows.Graphics.Holographic.HolographicFrame) class to present all swapchains for a frame once you're done drawing it.

From **DeviceResources::Present**
```
HolographicFramePresentResult presentResult = frame->PresentUsingCurrentPrediction();
HolographicFramePrediction^ prediction = frame->CurrentPrediction;
```

The image stabilization technique actually kicks when calling [HolographicFrame::PresentUsingCurrentPrediction](https://docs.microsoft.com/en-us/uwp/api/windows.graphics.holographic.holographicframe.presentusingcurrentprediction) method.

## Remote rendering with image stabilization
A normal rendering loop would look like:
1. Create a new holographic frame.
2. From its current prediction, get view and projection matrices for the left/right cameras (these values will change with every frame).
3. Send the above matrices to vertex shader for mvp matrix calculation.
4. Render scene to the camera back buffer.
5. Present frame (the frame being presented was created in step 1).

