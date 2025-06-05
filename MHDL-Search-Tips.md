# MHDL Search Tips & Strategies

This guide provides tips and strategies for effectively searching the Media History Digital Library's Lantern platform, whether you're searching manually or using automated tools.

## Understanding Lantern Search

### Basic Search Mechanics

Lantern uses keyword matching across OCR'd text from historical publications. Understanding how it works helps craft better searches:
- **AND is default:** Multiple keywords must all appear on the same page
- **Exact phrases:** Use quotes for exact matches: "The Wizard of Oz"
- **Case insensitive:** Searches ignore capitalization
- **OCR awareness:** Historical texts may have scanning errors

### Search URL Structure

Understanding the URL structure helps with advanced searches:

```
https://lantern.mediahist.org/catalog.json?
  keyword="keyword1"&
  second_keyword="keyword2"&
  search_field=advanced&
  op=AND&
  sort=score desc, dateStart desc&
  per_page=20&
  f_inclusive[collection][]=Hollywood Studio System&
  range[year][begin]=1938&
  range[year][end]=1940
```


***

## Effective Search Strategies

### 1. Title Searches

**Start broad, then narrow:**

* First try: "The Wizard of Oz"
* If too many results, add year: "The Wizard of Oz" 1939
* For common titles, add context: "The Wizard of Oz" MGM

**Handle articles intelligently:**
* Search both with and without "The/A/An"
* "Wizard of Oz" (without "The")
* Some publications dropped articles in listings

**Try abbreviations:**

* Long titles were often shortened in trade papers
* "Gone with the Wind" → "GWTW" or "Gone Wind"

### 2. Person Searches

**Author/Creator searches:**

* Full name: "L. Frank Baum"
* Last name only: "Baum"
* With film title: "Baum" "Wizard"

**Name variations:**
* "Fannie Hurst" vs "Fanny Hurst"
* "Gene Stratton-Porter" vs "Gene Stratton Porter"

**Director/Star searches:**
**Combine with film title for precision**
**"Judy Garland" "Wizard of Oz"**

### 3. Studio Searches

**Use both full names and abbreviations:**
* "Metro-Goldwyn-Mayer" AND "MGM"
* "RKO Radio Pictures" AND "RKO"
* "20th Century Fox" AND "Fox"

**Studio + context:**
* "MGM" production
* "Paramount" "box office"

### 4. Date Range Strategies

**For known release dates:**
* High confidence: ±1 year
* Medium confidence: ±2 years
* Low confidence: ±3 years

**For production coverage:**
* Search 1-2 years BEFORE release
* Labor/production issues often preceded release

**For reception/box office:**
* Search 1-2 years AFTER release
* Second-run and regional exhibitions

### 5. Collection Filtering

**Key collections for film research:**

* **Hollywood Studio System:** Trade papers, studio publications
* **Fan Magazines:** Photoplay, Modern Screen, etc.
* **Early Cinema:** Pre-1920 publications
* **Broadcasting & Recorded Sound:** Radio/TV crossover
* **Pressbooks:** Promotional materials


**Collection-specific strategies:**

* Fan magazines: Good for star coverage, adaptations
* Trade papers: Production news, box office, labor
* Technical journals: Cinematography, technology


### 6. Advanced Keyword Stacking

Lantern supports up to 3 keywords with AND operator:

**Box office searches:**

* Keyword 1: "Film Title"
* Keyword 2: "box office"
* Keyword 3: gross or receipts

**Production searches:**

* Keyword 1: "Film Title"
* Keyword 2: production
* Keyword 3: filming or started

### 7. OCR Error Workarounds

Common OCR substitutions in historical texts:

* l → 1 or i
* I → l or 1
* O → 0
* S → 5
* rn → m

**Example strategies:**

* If "Marlene" fails, try "Mar1ene"
* For "film", also try "fi1m"

### 8. Content Type Indicators

Search for specific types of coverage:

**Reviews:**
* "Film Title" review
* "Film Title" "rates high"
* "Film Title" "box office natural"

**Production news:**
* "Film Title" "started production"
* "Film Title" "goes before cameras"
* "Film Title" filming

**Labor/strikes:**
* "Studio Name" strike
* "Film Title" "picket line"
* "Studio Name" "labor dispute"


***


## Search Optimization Tips

### 1. Understand Publication Patterns

Different publications covered different aspects:

* **Variety:** Comprehensive, labor coverage
* **Photoplay:** Star focus, literary adaptations
* **BoxOffice:** Regional exhibition
* **Motion Picture Herald:** Exhibitor perspective

### 2. Use Temporal Context

**Silent era (pre-1928):**

* Titles often abbreviated
* Authors were major draws
* Different terminology ("photoplay" vs "film")

**Classical era (1930-1948):**

* Studio system dominant
* Extensive trade coverage
* Fan magazine peak

**Post-1948:**

* Fewer publications
* Television competition
* Changed terminology

### 3. Leverage Full Issue Scans

When you find relevant results:

* Check the full page on Internet Archive
* Often related articles appear nearby
* Look for photo captions
* Check adjacent pages

### 4. Research Efficiency

**Start with high-confidence searches:**
1. Exact title + year range
2. Add creator/studio if needed
3. Try variations only if necessary

**Batch similar searches:**

* If researching adaptations, search all author names first
* For studio research, group by studio


***


## Common Pitfalls to Avoid

**1. Over-specifying**

❌ "The Wizard of Oz" 1939 MGM "Victor Fleming" Technicolor

✅ "The Wizard of Oz" (then narrow if needed)

**2. Modern terminology**

❌ "The Great Train Robbery" movie

✅ "The Great Train Robbery" picture or photoplay

**3. Ignoring date ranges**

❌ Searching only in release year

✅ Searching ±2 years for better coverage

**4. Single search strategy**

❌ Only searching exact title

✅ Trying title, creator, studio, stars


***


## Example Search Patterns

### For Literary Adaptations

1. "Author Name" "Book Title"
2. "Book Title" novel
3. "Author Name" (with date filter)
4. "Book Title" adaptation

### For Labor History

1. "Film Title" strike
2. "Studio Name" "labor dispute"
3. "Studio Name" "work stoppage"
4. IATSE or "Screen Actors Guild"

### For Regional Reception

1. "Film Title" "box office"
2. "Film Title" exhibitor
3. "Film Title" "played well"
4. "Film Title" "small town"


***

## Tools and Resources

### Magic Lantern

Automated search tool that implements these strategies:

* Generates 15-30 searches per film
* Handles OCR variants
* Deduplicates results
* Scores by publication quality


### Direct API Access

For custom research:

* Search endpoint: /catalog.json
* Full text endpoint: /catalog/{id}/raw.json
* No authentication required


### Manual Search Interface

* Use Advanced Search for multiple keywords
* Export results for analysis
* Check "Search Highlights" links

***

## Getting Help

* MHDL Contact: [mhdl@commarts.wisc.edu](mailto:mhdl@commarts.wisc.edu)
* API Documentation: https://lantern.mediahist.org/api
* Lantern Platform: https://lantern.mediahist.org/
* Magic Lantern: https://github.com/nonmodernist/magic-lantern