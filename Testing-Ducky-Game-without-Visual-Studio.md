_hopefully an idiot-proof tutorial on how to download the game for testing_

# On Github
Go to **Actions** and select **Create Package** under **Workflows**

![1](https://user-images.githubusercontent.com/82574004/169817838-e526ba2b-86ca-4a57-872f-666b5677f78d.png)


Click **Run Workflow** and select the branch you want to create package from.
If you want to test the game in it's current state, select **main** branch.
If you want to test a new feature or a newly introduced change, select the branch to which it is commited.

Next, select the configurations you want to have available and press **Run workflow**.
**Debug configuration does not work without Visual Studio,** so testing without it, just focus on QA and Release!

![2](https://user-images.githubusercontent.com/82574004/169818811-6c6bb4a5-a927-424f-bd34-4d45e1705927.png)

After the workflow is finished (you'll see a green tick next to it), click and download the package at the bottom (it can be found under **Artifacts**)

![3](https://user-images.githubusercontent.com/82574004/169817929-90344b1f-efba-46e7-b934-5e45221180bb.png)

![4](https://user-images.githubusercontent.com/82574004/169817972-1a94ac7f-2711-441d-9394-3e6c39400884.png)

# On your PC
Unpack the downloaded Game.zip and open the folder with whichever configuration you want to test

![5](https://user-images.githubusercontent.com/82574004/169818009-6832b21b-e62d-49c2-b109-c1a44451dcf2.png)

Run the game by clicking the exe file

![6](https://user-images.githubusercontent.com/82574004/169818028-b019f0de-eaba-49be-bb0a-65599d73fc77.png)

Now you can play and test Ducky Game without Visual Studio
