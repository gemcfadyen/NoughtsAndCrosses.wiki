You task is to implement a tennis scoring program.Summary of tennis scoring: 1. A game is won by the first player to have won at   least four points in total and at least two points   more than the opponent.   2. The running score of each game is described in a   manner peculiar to tennis: scores from zero to three   points are described as "love", "fifteen", "thirty",   and "forty" respectively.   3. If at least three points have been scored by each   player, and the scores are equal, the score is "deuce".   4. If at least three points have been scored by each   side and a player has one more point than his opponent,   the score of the game is "advantage" for the player   in the lead.

http://cyber-dojo.com/?id=460539F98A 

tennisplayer
public class TennisPlayer{    
private int points;  
   public TennisPlayer(){        
this.points=0;    }   
 public void setPoints(int points){    
    this.points=points;    }     public int getPoints(){    
    return points;    }}

tennismatchgametest

TennisGameTest        

public void shouldSetScoreToLoveLoveWhenTheGameStarts() {       
 TennisGame tennisGame = new TennisGame(new TennisPlayer(), new TennisPlayer());           assertEquals(tennisGame.displayScore(), "Love:Love");     }     @Test    public void shouldSetScoreToDeuceWhenScoresAreEqualAndAbove3(){        TennisGame tennisGame = new TennisGame(new TennisPlayer(), new TennisPlayer());        tennisGame.playerOneScores(3);        tennisGame.playerTwoScores(3);                assertEquals(tennisGame.displayScore(), "Deuce");    }}


gamescore


public class GameScore{    private Map<Integer,String> scoreMap = new HashMap<Integer,String>();    public GameScore(){        scoreMap.put(0,"Love");    }              public String displayScore(int playerOnePoints, int playerTwoPoints){                String score;        if (playerOnePoints==playerTwoPoints&&playerOnePoints>2){            return "Deuce";        }                    score=scoreMap.get(playerOnePoints)+":"+scoreMap.get(playerTwoPoints);        return score;    }       }

tennisgame
public class TennisGame{    private TennisPlayer playerOne;    private TennisPlayer playerTwo;    private GameScore score;     public TennisGame(TennisPlayer firstPlayer, TennisPlayer secondPlayer){        this.playerOne = firstPlayer;        this.playerTwo = secondPlayer;        this.score = new GameScore();    }     public void playerOneScores(int points){        playerOne.setPoints(points);    }         public void playerTwoScores(int points){        playerTwo.setPoints(points);    }       public String displayScore(){        return score.displayScore(playerOne.getPoints(), playerTwo.getPoints());    } }