# Some Significant Changes
### Cop Added
I made a change - added another cop. I did this because of the fact that a player can camp at the bottom of the screen and avoid all cops forever. I changed the for loop (the i < 6) from( i < 5.)

`            for (int i = 0; i < 6; i++)
            {
                area[i] = new Rectangle(x, y + 70 * i, 40, 40);
                copSpeed[i] = speed.Next(1, 15);
            }`

### High Score
Adding a high score was a very good decision as a high score encourages people to play again and try and beat their high score.

`              if (score > highScore)
                {
                    MessageBox.Show("Congratulations, you got a new high score of " + "" + score + "" + "!");
                    highScore = score;
                    highScoreLbl.Text = highScore.ToString();
                }`

### Score Cap
I added a score cap - a way to beat the game. The required score is 70 for easy, 100 for medium and 150 for hard.
I put this in place with my checkScore function:

`            if (score == 70 || score > 70 && difficulty == 3) //checks if it is easy and player has met required score
            {    
                TmrCop.Enabled = false;
                TmrRobber.Enabled = false;
                TmrRobber.Enabled = false;
                MessageBox.Show("Congratulations, you escaped the cops on Easy!" + "Next time, change the difficulty to make it harder!");
            }
            if (score == 100 || score > 100 && difficulty == 2) //checks if it is medium and player has met required score
            {
                TmrCop.Enabled = false;
                TmrRobber.Enabled = false;
                TmrRobber.Enabled = false;
                MessageBox.Show("Congratulations, you escaped the cops on Medium!" + "Next time, change the difficulty to make it harder!");
            }
            if (score == 150 || score > 150 && difficulty == 1) //checks if it is hard and player has met required score
            {
                TmrCop.Enabled = false;
                TmrRobber.Enabled = false;
                TmrRobber.Enabled = false;
                MessageBox.Show("Congratulations, you escaped the cops on Hard!" + "Harder levels coming soon(well maybe)!");
            }
        }`

### Code Redeemer
Another feature I added was a code redeemer. The player enters a code and the redeemer checks whether it is valid or not. I did this mainly to test my skills, not because it is a critical part of the game. I kept it because I thought it could be a bit of fun for people to guess codes.

  `       private void redeemButton_Click(object sender, EventArgs e)
        {
            // codes check if it is entered correctly
            if (redeemCode.Text == "CODE GOES HERE")
            {
                MessageBox.Show("MESSAGE WILL APPEAR");
                // result of code will appear here
            }

        }`