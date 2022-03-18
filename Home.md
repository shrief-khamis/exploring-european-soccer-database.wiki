Welcome to the exploring-european-soccer-database wiki!

Here are some code chunks and screenshots of the output:
### Comparing different leagues across some metrics

```
SELECT 
	l.name AS league,
	m.season,
	COUNT(DISTINCT home_team_api_id) AS team_count,
	COUNT(*) AS match_count,
	SUM(home_team_goal + away_team_goal) AS goal_count,
	ROUND(SUM(home_team_goal + away_team_goal)/COUNT(DISTINCT home_team_api_id), 2) AS goals_per_team,
	ROUND(SUM(home_team_goal + away_team_goal)/COUNT(*),2) AS goals_per_match
FROM match AS m
INNER JOIN league AS l
ON m.league_id = l.id
GROUP BY league, season
ORDER BY goals_per_team DESC;
```

And this is the result:

![image](https://user-images.githubusercontent.com/98948440/158988352-0db09ef0-cf97-45d7-9035-85edcee85e99.png)

Extra filtering can be done, for example: filtering for the English league alone to compare seasons would give us:

![image](https://user-images.githubusercontent.com/98948440/158988919-e053b207-5d5e-4453-a739-df097db243b4.png)



### Some general info about the time regularities of each league

```
SELECT
	l.name AS league,
	m.season AS season,
	COUNT(m.date) AS match_days,
	MIN(m.date) AS start_date,
	MAX(m.date) AS end_date,
	(MAX(m.date) - MIN(m.date)) * INTERVAL '1 day' AS time_period
FROM match AS m
LEFT JOIN league AS l
ON m.league_id = l.id
GROUP BY league, season
ORDER BY season;
```

The result:

![image](https://user-images.githubusercontent.com/98948440/158989751-4d3eaba7-4d53-4eb3-8198-d8fbc9fddaf9.png)


### Getting the promoted or relegated teams any season, any league
For example, getting the promoted teams to 2015/2016 English Premier League:

```
SELECT 
	DISTINCT t.team_long_name AS teams1516
FROM match AS m
LEFT JOIN league AS l
ON m.league_id = l.id
LEFT JOIN team AS t
ON m.home_team_api_id = t.team_api_id
WHERE m.season = '2015/2016' 
	AND l.name = 'England Premier League'
EXCEPT 
	(SELECT 
		DISTINCT t.team_long_name AS teams1415
	FROM match AS m
	LEFT JOIN league AS l
	ON m.league_id = l.id
	LEFT JOIN team AS t
	ON m.home_team_api_id = t.team_api_id
	WHERE m.season = '2014/2015' 
		AND l.name = 'England Premier League');
```

![image](https://user-images.githubusercontent.com/98948440/158989996-1708574a-d401-4994-88d5-2ca24c75a931.png)


### Getting the track record of a specific team, in a specific season:

```
WITH team_track AS 
    (
    SELECT
        m.date,
        m.stage,
        CASE WHEN m.home_team_api_id = t.team_api_id THEN t.team_long_name
            ELSE (
                SELECT team_long_name
                FROM team
                WHERE team_api_id = m.home_team_api_id
            ) END AS home_team,
        m.home_team_goal,
        m.away_team_goal,
        CASE WHEN m.away_team_api_id = t.team_api_id THEN t.team_long_name
            ELSE (
                SELECT team_long_name
                FROM team
                WHERE team_api_id = m.away_team_api_id
            ) END AS away_team
    FROM match AS m
    LEFT JOIN team AS t
    ON m.home_team_api_id = t.team_api_id OR m.away_team_api_id = t.team_api_id
    WHERE m.season = '2014/2015' AND t.team_long_name = 'Liverpool'
    )
SELECT
    stage,
    home_team,
    home_team_goal AS home_goals,
    away_team_goal AS away_goals,
    away_team,
    SUM(CASE WHEN home_team = 'Liverpool' THEN home_team_goal
    ELSE away_team_goal END) OVER(ORDER BY stage ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
    AS scored,
    SUM(CASE WHEN home_team = 'Liverpool' THEN away_team_goal
    ELSE home_team_goal END) OVER(ORDER BY stage ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
    AS received,
    (SUM(CASE WHEN home_team = 'Liverpool' THEN home_team_goal
    ELSE away_team_goal END) OVER(ORDER BY stage ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW))-
    (SUM(CASE WHEN home_team = 'Liverpool' THEN away_team_goal
    ELSE home_team_goal END) OVER(ORDER BY stage ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)) AS goal_diff,
    SUM(CASE
    WHEN home_team = 'Liverpool' AND home_team_goal > away_team_goal THEN 3
    WHEN home_team != 'Liverpool' AND home_team_goal > away_team_goal THEN 0
    WHEN home_team = 'Liverpool' AND home_team_goal < away_team_goal THEN 0
    WHEN home_team != 'Liverpool' AND home_team_goal < away_team_goal THEN 3
    ELSE 1 END) OVER(ORDER BY stage ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
    AS points
FROM team_track
ORDER BY stage;
```

The result:

![image](https://user-images.githubusercontent.com/98948440/158991110-840cc588-66c8-4190-8996-65fe0d95ceb6.png)


Another team, another season:

![image](https://user-images.githubusercontent.com/98948440/158991829-3dce73e7-2c8a-4843-9cdb-16fd9eda667f.png)


### Getting the league standing

```
WITH home AS (
    SELECT
    t.team_long_name AS team,
    COUNT(*) AS played,
    SUM(home_team_goal) AS scored_home,
    SUM(away_team_goal) AS received_home,
    SUM(CASE WHEN home_team_goal > away_team_goal THEN 1
         ELSE 0 END) AS home_wins,
    SUM(CASE WHEN home_team_goal = away_team_goal THEN 1
         ELSE 0 END) AS home_draws,
    SUM(CASE WHEN home_team_goal < away_team_goal THEN 1
         ELSE 0 END) AS home_losses,
    SUM(CASE WHEN home_team_goal > away_team_goal THEN 3
         WHEN home_team_goal < away_team_goal THEN 0
         ELSE 1 END) AS home_points
FROM match AS m
LEFT JOIN league AS l
ON m.league_id = l.id
LEFT JOIN team AS t
ON m.home_team_api_id = t.team_api_id
WHERE m.season = '2015/2016' AND l.name = 'England Premier League'
GROUP BY t.team_long_name
),
away AS (
    SELECT
        t.team_long_name AS team,
        COUNT(*) AS played,
        SUM(away_team_goal) AS scored_away,
        SUM(home_team_goal) AS received_away,
        SUM(CASE WHEN home_team_goal < away_team_goal THEN 1
            ELSE 0 END) AS away_wins,
        SUM(CASE WHEN home_team_goal = away_team_goal THEN 1
            ELSE 0 END) AS away_draws,
        SUM(CASE WHEN home_team_goal > away_team_goal THEN 1
            ELSE 0 END) AS away_losses,
        SUM(CASE WHEN home_team_goal < away_team_goal THEN 3
            WHEN home_team_goal > away_team_goal THEN 0
            ELSE 1 END) AS away_points
    FROM match AS m
    LEFT JOIN league AS l
    ON m.league_id = l.id
    LEFT JOIN team AS t
    ON m.away_team_api_id = t.team_api_id
    WHERE m.season = '2015/2016' AND l.name = 'England Premier League'
    GROUP BY t.team_long_name
)
SELECT
    home.team,
    home.played + away.played AS MP,
    home.home_wins + away.away_wins AS W,
    home.home_draws + away.away_draws AS D,
    home.home_losses + away.away_losses AS L,
    home.scored_home + away.scored_away AS GF,
    home.received_home + away.received_away AS GA,
    (home.scored_home + away.scored_away) - (home.received_home + away.received_away) AS GD,
    home.home_points + away.away_points AS Pts
FROM home
INNER JOIN away
ON home.team = away.team
ORDER BY Pts DESC, GD DESC, team;
```

The English Premier League, season 2015/2016:

![image](https://user-images.githubusercontent.com/98948440/158992606-3e42447f-1247-4362-aa30-b0b8a45cf211.png)


The Italian League, season 2012/2013 on Christmas day:

![image](https://user-images.githubusercontent.com/98948440/158993131-1ab9485d-1a85-4eaa-922c-d6c4c764c779.png)

