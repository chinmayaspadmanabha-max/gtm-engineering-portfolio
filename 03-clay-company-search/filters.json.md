{
  "name": "honey-money-find-companies-v1",
  "note": "My own filter spec, not Clay's export format",
  "source": "Clay Find Companies, free plan",
  "date": "2026-12-21",
  "filters": {
    "industry": ["Software Development", "Technology, Information and Internet"],
    "employees_min": 10,
    "employees_max": 100,
    "founded_year_min": 2019,
    "hq_country": "United States",
    "products_and_services_similar_to": ["B2B", "SaaS", "B2B SaaS platform"],
    "description_excludes": ["staffing", "recruiting", "talent"]
  },
  "after_import_cleanup": {
    "drop_size_bucket": ["2-10"],
    "drop_name_contains": ["acquired"]
  },
  "results": {
    "preview_estimate": 49,
    "rows_imported": 32,
    "rows_after_cleanup": 21,
    "rows_judged_fit": 19,
    "overlap_with_day_2": 0,
    "credits_used": 0
  }
}