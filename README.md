# 🎵 Music Store Database Analysis

A SQL-based data analysis project built on a digital music store database. It explores customer behavior, sales performance, artist popularity, and regional trends using structured queries across a relational schema.

---

## 📁 Project Structure

```
music-store-analysis/
│
├── data/                        # Raw CSV data files
│   ├── album.csv                # 347 albums
│   ├── artist.csv               # 275 artists
│   ├── customer.csv             # 59 customers
│   ├── employee.csv             # 9 employees
│   ├── genre.csv                # 25 genres
│   ├── invoice.csv              # 614 invoices
│   ├── invoice_line.csv         # 4,757 line items
│   ├── media_type.csv           # 5 media types
│   ├── playlist.csv             # 18 playlists
│   ├── playlist_track.csv       # 8,715 playlist-track mappings
│   └── track.csv                # 3,503 tracks
│
├── Music_Store_database.sql          # Full database dump
├── Music_Store-_Create_Tables_Query.txt  # DDL — table creation scripts
├── Music_Store_Query.sql             # All analysis queries (Easy → Advanced)
│
└── schema_diagram.png           # Visual ERD of the database
```

---

## 🗃️ Database Schema

The database consists of **11 tables** with the following relationships:

| Table | Description |
|---|---|
| `employee` | Store staff with hierarchy via `reports_to` |
| `customer` | Customer details with assigned support rep |
| `invoice` | Purchase headers with billing info and totals |
| `invoice_line` | Individual line items per invoice |
| `track` | Songs with metadata (length, price, genre, album) |
| `album` | Album titles linked to artists |
| `artist` | Music artists |
| `genre` | Music genre classifications |
| `media_type` | Audio format types (MP3, AAC, etc.) |
| `playlist` | Named playlists |
| `playlist_track` | Many-to-many: playlists ↔ tracks |

**Key relationships:**
- `customer` → `employee` (via `support_rep_id`)
- `invoice` → `customer`
- `invoice_line` → `invoice` + `track`
- `track` → `album` → `artist`
- `track` → `genre`, `media_type`
- `playlist_track` → `playlist` + `track`

---

## 🔍 Analysis Questions

### 🟢 Easy
| # | Question |
|---|---|
| Q1 | Who is the senior most employee based on job title? |
| Q2 | Which countries have the most invoices? |
| Q3 | What are the top 3 invoice totals? |
| Q4 | Which city generated the highest total invoice revenue? |
| Q5 | Who is the best (highest-spending) customer? |

### 🟡 Moderate
| # | Question |
|---|---|
| Q1 | Which customers listen to Rock music? (email list, alphabetical) |
| Q2 | Which top 10 rock artists have the most tracks in the dataset? |
| Q3 | Which tracks are longer than the average track length? |

### 🔴 Advanced
| # | Question |
|---|---|
| Q1 | How much has each customer spent on the best-selling artist? |
| Q2 | What is the most popular genre in each country? |
| Q3 | Who is the top-spending customer in each country? |

---

## 🛠️ Setup & Usage

### Prerequisites
- PostgreSQL 12+ (or any SQL-compatible database)

### Getting Started

1. **Clone or download** this repository.

2. **Create the tables** using the DDL script:
   ```sql
   \i Music_Store-_Create_Tables_Query.txt
   ```

3. **Load the full database** from the SQL dump:
   ```sql
   \i Music_Store_database.sql
   ```
   Or import the individual CSV files into each table using your preferred tool (pgAdmin, DBeaver, psql `\copy`, etc.).

4. **Run the analysis queries**:
   ```sql
   \i Music_Store_Query.sql
   ```

---

## 💡 Key Insights (Sample Findings)

- **Prague** ranks as the top city by total invoice revenue — ideal for a promotional Music Festival.
- **Rock** is the dominant genre across most countries in the dataset.
- The best-selling artist drives significant individual customer spend, discoverable via the CTE query in Q3 Advanced.
- Customer support is hierarchical — each customer maps to an employee via `support_rep_id`.

---

## 🧰 SQL Techniques Used

- `JOIN` (INNER, multiple tables)
- Subqueries and `WHERE ... IN (...)`
- Aggregate functions: `SUM`, `COUNT`, `AVG`, `MAX`
- `GROUP BY` / `ORDER BY` / `LIMIT`
- Common Table Expressions (`WITH ... AS`)
- Window functions: `ROW_NUMBER() OVER (PARTITION BY ...)`
- Recursive CTEs (`WITH RECURSIVE`)

---

## 📊 Data Summary

| Table | Row Count |
|---|---|
| Artists | 275 |
| Albums | 347 |
| Tracks | 3,503 |
| Customers | 59 |
| Employees | 9 |
| Invoices | 614 |
| Invoice Lines | 4,757 |
| Playlists | 18 |
| Playlist Tracks | 8,715 |

---
