# ScoreKeeper table設計

usersテーブルから見てindivudual_resultsテーブルは1対多
individual_resultsテーブルから見てgamesテーブルは多対1
individual_resultsテーブルから見てroles,result, result_wayテーブルは多対1

## users
- id (integer)
- name (string)

## individual_results 
- id (integer)
- user_id (integer, 外部)
- game_id  (integer, 外部)
- role_id  (integer, 外部)
- result_id  (integer, 外部)　0が負け1が勝ちなど　
- result_day (integer, nullable)
- result_way_id (integer, 外部)　吊られ？　これもidにすべき？
- note (text, nullable)

## games
- id (integer)
- date (date)
- event_name (string)
- situation (string)
- total_participants (integer)
- note (text, nullable)

## roles
- id (integer)
- name (string)
- results
- id (integer)
- name (string)
## result ways
- id
- name


次の段階

## leagues
- id
- name
## leagues_game(多対多の中間テーブル)
- id
- league_id
- game_id
## leagues_participants(多対多の中間テーブル)
- id
- league_id
- user_id


