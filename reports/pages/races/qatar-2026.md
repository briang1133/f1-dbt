---
title: 2026 Qatar Grand Prix — Winner Breakdown
---

```sql qatar_winner
select
    meeting_name,
    race_date,
    driver_full_name,
    driver_acronym,
    team_name,
    winning_margin_seconds,
    avg_clean_lap_seconds,
    fastest_lap_seconds,
    avg_stop_duration_seconds,
    total_pit_lane_seconds,
    max_speed_trap_kph,
    tyre_strategy,
    winner_vs_p2_avg_lap_s,
    winner_vs_p2_s1_s,
    winner_vs_p2_s2_s,
    winner_vs_p2_s3_s,
    winner_vs_p2_pit_lane_s
from f1_duckdb.race_breakdown
where session_key = 11428 and is_winner = true
```

```sql qatar_p2
select
    driver_full_name,
    team_name,
    avg_clean_lap_seconds,
    fastest_lap_seconds,
    avg_stop_duration_seconds,
    total_pit_lane_seconds,
    max_speed_trap_kph,
    tyre_strategy
from f1_duckdb.race_breakdown
where session_key = 11428 and finish_position = 2
```

```sql qatar_p3
select
    driver_full_name,
    team_name,
    gap_to_leader_seconds,
    avg_clean_lap_seconds,
    fastest_lap_seconds,
    avg_stop_duration_seconds,
    total_pit_lane_seconds,
    delta_vs_winner_pit_lane_s,
    max_speed_trap_kph,
    tyre_strategy
from f1_duckdb.race_breakdown
where session_key = 11428 and finish_position = 3
```

**Date:** <Value data={qatar_winner} column=race_date /> · **Circuit:** Lusail International Circuit · **Winner:** **<Value data={qatar_winner} column=driver_full_name />** (<Value data={qatar_winner} column=team_name />)

<Grid cols=4>
  <BigValue data={qatar_winner} value=winning_margin_seconds fmt='0.000"s"' title="Winning Margin vs P2" />
  <BigValue data={qatar_winner} value=winner_vs_p2_avg_lap_s fmt='+0.000"s";-0.000"s";0.000"s"' title="Clean Lap Delta vs P2" />
  <BigValue data={qatar_winner} value=fastest_lap_seconds fmt='0.000"s"' title="Fastest Lap (Lap 37)" />
  <BigValue data={qatar_winner} value=winner_vs_p2_pit_lane_s fmt='+0.00"s";-0.00"s";0.00"s"' title="Pit Lane Time vs P2" />
</Grid>

## Executive Summary: Three Reasons Kimi Antonelli Dominated Qatar 2026

Unlike the razor-thin pit-lane duel in Las Vegas, Qatar 2026 was a **<Value data={qatar_winner} column=winning_margin_seconds fmt="0.000" />s** demolition—the **largest winning margin of the entire 2025–2026 dataset**—delivering a commanding **<Value data={qatar_winner} column=team_name /> 1-2** ahead of **<Value data={qatar_p2} column=driver_full_name />** and **<Value data={qatar_p3} column=driver_full_name />** (<Value data={qatar_p3} column=team_name />, +<Value data={qatar_p3} column=gap_to_leader_seconds fmt="0.000" />s). Three decisive factors separated Antonelli from the field:

1. **Relentless Stint 2 Comeback & Stint 3 Demolition:** After a Lap 11 double-stack behind Russell dropped Antonelli **9.0s behind by Lap 14**, he erased the entire deficit on identical Hard tires in Stint 2 (`87.830s` vs. Russell's `88.164s`, closing to **0.51s** by Lap 30). Once released into clean air on his final 22-lap Hard stint, Antonelli unleashed an `86.200s` average—**1.088s/lap faster than Russell** (`87.288s`) and **0.950s/lap faster than Piastri** (`87.150s`)—headlined by a blistering **<Value data={qatar_winner} column=fastest_lap_seconds fmt="0.000" />s** fastest lap on Lap 37 (over a full second quicker than Russell's <Value data={qatar_p2} column=fastest_lap_seconds fmt="0.000" />s).
2. **All-Three-Sector Superiority & Straight-Line Punch:** Antonelli beat Russell in **every single sector** (<Value data={qatar_winner} column=winner_vs_p2_s1_s fmt="+0.000;-0.000" />s in S1, <Value data={qatar_winner} column=winner_vs_p2_s2_s fmt="+0.000;-0.000" />s in S2, <Value data={qatar_winner} column=winner_vs_p2_s3_s fmt="+0.000;-0.000" />s in S3). Against McLaren and Red Bull, Mercedes paired a **<Value data={qatar_winner} column=max_speed_trap_kph fmt="0" /> kph** top speed (+17 kph over Piastri's <Value data={qatar_p3} column=max_speed_trap_kph fmt="0" /> kph) with massive advantages in Sector 1 (`0.42–0.48s/lap`) and Sector 3 (`0.30–0.35s/lap`), easily overwhelming rivals' small `0.07–0.11s/lap` edge in Sector 2.
3. **Lap 34–35 Pit Swing Sealed the Mercedes Battle (While Pure Pace Overwhelmed Rivals' Pit Edge):** Mercedes's Lap 11 double-stack (`4.20s` stationary / `34.21s` lane) left Antonelli **5.28s to 6.03s slower** in total pit lane time than Piastri (<Value data={qatar_p3} column=total_pit_lane_seconds fmt="0.00" />s), Verstappen (`56.88s`), and Norris (`56.13s`)—yet his **<Value data={qatar_winner} column=winner_vs_p2_avg_lap_s fmt="+0.000;-0.000" />s/lap** clean-air pace advantage crushed that pit-lane deficit six times over. Against Russell, a **10.30s stationary stop** on Lap 34 (`35.90s` lane) vs. Antonelli's **elite 2.30s stop** on Lap 35 (`27.95s` lane) created a **7.95s single-stop swing** that locked in clean air for Stint 3.

---

## 1. Where the Race Was Won: Stint-by-Stint Pace & Cumulative Gap

```sql qatar_stint_pace_chart
select
    'Stint ' || cast(cast(s.stint_number as integer) as varchar) as stint,
    s.driver_acronym || ' P' || cast(cast(b.finish_position as integer) as varchar) as driver,
    round(s.avg_clean_lap_seconds, 3) as avg_clean_lap_s,
    s.stint_number,
    b.finish_position
from f1_duckdb.stint_pace s
inner join f1_duckdb.race_breakdown b
    on s.session_key = b.session_key
    and s.driver_number = b.driver_number
where s.session_key = 11428 and b.finish_position <= 4
order by s.stint_number, b.finish_position
```

```sql qatar_gap_to_ant
with cum as (
    select
        driver_acronym,
        lap_number,
        sum(lap_duration_seconds) over (partition by driver_acronym order by lap_number) as cum_s
    from f1_duckdb.race_laps
    where
        session_key = 11428
        and driver_acronym in ('ANT', 'RUS', 'PIA', 'VER')
),
ant_cum as (
    select lap_number, cum_s as ant_cum_s
    from cum
    where driver_acronym = 'ANT'
)
select
    c.lap_number,
    c.driver_acronym,
    round(c.cum_s - a.ant_cum_s, 2) as gap_to_ant_s
from cum c
inner join ant_cum a on c.lap_number = a.lap_number
where c.driver_acronym != 'ANT'
order by c.lap_number, c.driver_acronym
```

<Grid cols=2>
  <BarChart
      data={qatar_stint_pace_chart}
      x=stint
      y=avg_clean_lap_s
      series=driver
      type=grouped
      title="Average Clean Lap Time by Stint — Top 4 (seconds)"
      subtitle="Lower is faster — Antonelli stretched his edge from dead-even in Stint 1 to -1.09s/lap in Stint 3"
      yAxisTitle="Avg Clean Lap (s)"
      yMin=85
      sort=false
  />
  <LineChart
      data={qatar_gap_to_ant}
      x=lap_number
      y=gap_to_ant_s
      series=driver_acronym
      title="Rival Cumulative Gap to Antonelli Across All 57 Laps"
      subtitle="Negative = ahead of ANT (Russell led by 9.0s on Lap 14 before ANT hunted him down)"
      xAxisTitle="Lap Number"
      yAxisTitle="Gap to ANT (seconds)"
  />
</Grid>

---

## 2. Sector-by-Sector Dominance & Top-Speed Advantage

Positive values mean the rival was **slower** than Antonelli in that sector; negative values mean the rival was **faster** than Antonelli.

```sql qatar_sector_deltas
select
    driver_acronym || ' P' || cast(cast(finish_position as integer) as varchar) as driver,
    'Sector 1' as sector,
    delta_vs_winner_s1_s as delta_vs_ant_s
from f1_duckdb.race_breakdown
where session_key = 11428 and finish_position between 2 and 5
union all
select
    driver_acronym || ' P' || cast(cast(finish_position as integer) as varchar) as driver,
    'Sector 2' as sector,
    delta_vs_winner_s2_s as delta_vs_ant_s
from f1_duckdb.race_breakdown
where session_key = 11428 and finish_position between 2 and 5
union all
select
    driver_acronym || ' P' || cast(cast(finish_position as integer) as varchar) as driver,
    'Sector 3' as sector,
    delta_vs_winner_s3_s as delta_vs_ant_s
from f1_duckdb.race_breakdown
where session_key = 11428 and finish_position between 2 and 5
```

```sql qatar_speed_trap
select
    driver_acronym || ' P' || cast(cast(finish_position as integer) as varchar) as driver,
    max_speed_trap_kph as top_speed_kph,
    finish_position
from f1_duckdb.race_breakdown
where session_key = 11428 and finish_position <= 6
order by finish_position
```

<Grid cols=2>
  <BarChart
      data={qatar_sector_deltas}
      x=sector
      y=delta_vs_ant_s
      series=driver
      type=grouped
      title="Rival Sector Delta vs. Antonelli (s/lap)"
      subtitle="ANT beat RUS in all 3 sectors and gained 0.7–0.8s/lap across S1 + S3"
      yAxisTitle="Seconds vs ANT (+ = slower)"
      sort=false
  />
  <BarChart
      data={qatar_speed_trap}
      x=driver
      y=top_speed_kph
      title="Peak Speed Trap (kph) — Top 6"
      subtitle="Antonelli hit 351 kph (+10 over RUS, +17 over PIA)"
      yAxisTitle="kph"
      yMin=320
      yMax=360
      labels=true
      sort=false
  />
</Grid>

---

## 3. Pit Lane Execution: The Lap 11 Double-Stack & Lap 34 Swing

```sql qatar_stop_by_stop
with ranked_stops as (
    select
        b.finish_position,
        p.driver_acronym || ' P' || cast(cast(b.finish_position as integer) as varchar) as driver,
        'Stop ' || cast(cast(row_number() over (partition by p.driver_number order by p.lap_number) as integer) as varchar) as stop_label,
        p.stop_duration_seconds as stationary_stop_s
    from f1_duckdb.pit_stops p
    inner join f1_duckdb.race_breakdown b
        on p.session_key = b.session_key
        and p.driver_number = b.driver_number
    where p.session_key = 11428 and b.finish_position <= 6
)
select
    driver,
    stop_label,
    stationary_stop_s
from ranked_stops
order by finish_position, stop_label
```

```sql qatar_pit_comparison
select
    driver_acronym || ' P' || cast(cast(finish_position as integer) as varchar) as driver,
    team_name,
    finish_position,
    avg_stop_duration_seconds as avg_stationary_stop_s,
    total_pit_lane_seconds as total_pit_lane_s,
    delta_vs_winner_pit_lane_s as pit_delta_vs_ant_s
from f1_duckdb.race_breakdown
where session_key = 11428 and finish_position <= 6
order by finish_position
```

<Grid cols=2>
  <BarChart
      data={qatar_stop_by_stop}
      x=driver
      y=stationary_stop_s
      series=stop_label
      type=grouped
      title="Stop 1 vs. Stop 2 Stationary Time (s)"
      subtitle="ANT 4.2s → 2.3s; RUS suffered a 10.3s Stop 2"
      yAxisTitle="Seconds"
      yFmt="0.0"
      yMax=12
      labels=true
      sort=false
  />
  <BarChart
      data={qatar_pit_comparison}
      x=driver
      y=pit_delta_vs_ant_s
      title="Total Pit Lane Delta vs. Antonelli (s)"
      subtitle="McLaren/Red Bull gained 5.3–6.0s in pits, lost on pace"
      yAxisTitle="Delta vs ANT (+ = slower)"
      yFmt="+0.00;-0.00;0.00"
      yMax=5
      labels=true
      sort=false
  />
</Grid>

---

## 4. Lap-by-Lap Pace Battle: Antonelli vs. Russell vs. Piastri vs. Verstappen

```sql qatar_lap_battle
select
    lap_number,
    driver_acronym,
    round(lap_duration_seconds, 3) as lap_time_s
from f1_duckdb.race_laps
where
    session_key = 11428
    and driver_acronym in ('ANT', 'RUS', 'PIA', 'VER')
    and lap_number > 1
    and not is_pit_out_lap
    and lap_duration_seconds < 90
order by lap_number, driver_acronym
```

<LineChart
    data={qatar_lap_battle}
    x=lap_number
    y=lap_time_s
    series=driver_acronym
    title="Clean Racing Lap Times Across All 57 Laps (ANT vs. RUS vs. PIA vs. VER)"
    subtitle="Excludes Lap 1, pit-in/pit-out, and VSC laps (>=90s) — notice ANT dropping into the 85s–86s after Lap 36"
    xAxisTitle="Lap Number"
    yAxisTitle="Lap Time (seconds)"
    yMin=85
    yMax=90
/>

---

## 5. Tire Stint Breakdown (Top 6 Finishers)

```sql qatar_stints
select
    b.finish_position as pos,
    s.driver_acronym as driver,
    s.team_name as team,
    s.stint_number as stint,
    s.compound,
    s.lap_start,
    s.lap_end,
    s.stint_laps as laps,
    s.avg_clean_lap_seconds as avg_clean_lap_s,
    s.fastest_stint_lap_seconds as best_lap_s,
    s.max_speed_trap_kph as top_kph
from f1_duckdb.stint_pace s
inner join f1_duckdb.race_breakdown b
    on s.session_key = b.session_key
    and s.driver_number = b.driver_number
where s.session_key = 11428 and b.finish_position <= 6
order by b.finish_position, s.stint_number
```

<DataTable data={qatar_stints} rows=18>
    <Column id=pos title="Pos" fmt="0" />
    <Column id=driver title="Driver" />
    <Column id=team title="Team" />
    <Column id=stint title="Stint" fmt="0" />
    <Column id=compound title="Compound" />
    <Column id=lap_start title="Start Lap" fmt="0" />
    <Column id=lap_end title="End Lap" fmt="0" />
    <Column id=laps title="Laps" fmt="0" />
    <Column id=avg_clean_lap_s title="Avg Clean Lap (s)" fmt="0.000" />
    <Column id=best_lap_s title="Best Lap (s)" fmt="0.000" />
    <Column id=top_kph title="Top kph" fmt="0" />
</DataTable>

---

## 6. Year-over-Year Contrast: Qatar 2025 vs. 2026

```sql qatar_yoy
select
    season_year,
    driver_full_name as winner,
    team_name as team,
    winning_margin_seconds as margin_s,
    avg_clean_lap_seconds as avg_lap_s,
    avg_stop_duration_seconds as stop_s,
    max_speed_trap_kph as top_kph,
    tyre_strategy
from f1_duckdb.race_breakdown
where circuit_short_name = 'Lusail' and is_winner = true
order by season_year desc
```

<DataTable data={qatar_yoy}>
    <Column id=season_year title="Season" fmt="0" />
    <Column id=winner title="Winner" />
    <Column id=team title="Team" />
    <Column id=margin_s title="Margin vs P2 (s)" fmt="0.000" />
    <Column id=avg_lap_s title="Avg Clean Lap (s)" fmt="0.000" />
    <Column id=stop_s title="Avg Stop (s)" fmt="0.00" />
    <Column id=top_kph title="Top Speed (kph)" fmt="0" />
    <Column id=tyre_strategy title="Strategy" />
</DataTable>

---

## 7. Full 2026 Qatar Classification & Winner Deltas

```sql qatar_full_grid
select
    finish_position as pos,
    driver_acronym as driver,
    driver_full_name as name,
    team_name as team,
    gap_to_leader_seconds as gap_s,
    avg_clean_lap_seconds as avg_lap_s,
    delta_vs_winner_avg_lap_s as lap_delta_s,
    avg_stop_duration_seconds as stop_s,
    delta_vs_winner_pit_lane_s as pit_delta_s,
    max_speed_trap_kph as top_kph,
    tyre_strategy
from f1_duckdb.race_breakdown
where session_key = 11428
order by finish_position asc nulls last
```

<DataTable data={qatar_full_grid} search=true rows=22>
    <Column id=pos title="Pos" fmt="0" />
    <Column id=driver title="Code" />
    <Column id=name title="Driver" />
    <Column id=team title="Team" />
    <Column id=gap_s title="Gap (s)" fmt="0.000" />
    <Column id=avg_lap_s title="Avg Lap (s)" fmt="0.000" />
    <Column id=lap_delta_s title="Lap vs ANT (s)" fmt="+0.000;-0.000;0.000" />
    <Column id=stop_s title="Avg Stop (s)" fmt="0.00" />
    <Column id=pit_delta_s title="Pit vs ANT (s)" fmt="+0.00;-0.00;0.00" />
    <Column id=top_kph title="Top kph" fmt="0" />
    <Column id=tyre_strategy title="Strategy" />
</DataTable>

[← Back to All Race Reports](/)
