_hopefully an idiot-proof tutorial on how to download the game for testing_

# On Github
Go to **Actions** and select **Create Package** under **Workflows**

![1](https://user-images.githubusercontent.com/82574004/169820475-6b6e727d-cf2e-402a-acec-8965e3a82d71.png)

Click **Run Workflow** and select the branch you want to create package from.
If you want to test the game in it's current state, select the **main** branch.
If you want to test a new feature or a newly introduced change, select the branch to which it is commited.

Next, select the configurations you want to have available and press **Run workflow**.
**Debug configuration does not work without Visual Studio,** so testing without it, just focus on QA and Release!

![2](https://user-images.githubusercontent.com/82574004/169820543-4d1f918a-3595-412b-b02e-8f766dc6debe.png)

After the workflow is finished (you'll see a green tick next to it), click and download the package at the bottom (it can be found under **Artifacts**)

![3](https://user-images.githubusercontent.com/82574004/169820577-63470f94-b667-442f-9005-8afe12d77c63.png)

![4](https://user-images.githubusercontent.com/82574004/169820599-a917d6c8-5bde-47bc-be8f-a23685e3d870.png)

# On your PC
Unpack the downloaded Game.zip and open the folder with whichever configuration you want to test

![5](https://user-images.githubusercontent.com/82574004/169820632-00cfd0f2-89b8-4935-98a1-ea4ff04bdce1.png)

Run the game by clicking the exe file

![6](https://user-images.githubusercontent.com/82574004/169820655-a5dfcd75-4ec5-4503-b812-9d59f1ca9f12.png)

Now you can play and test Ducky Game without Visual Studio
