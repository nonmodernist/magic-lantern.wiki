# Something like a roadmap

## 🎯 High Priority: Pattern & Profile Refinement
### Publication Pattern Improvements

- [ ] Audit `base-patterns.js` against actual Lantern item IDs to catch missed publications
- [ ] Add patterns for publications mentioned in profiles but missing from base patterns
- [ ] Test regex patterns with edge cases (abbreviated titles, OCR errors in IDs)
- [ ] Document which patterns catch which ID variations for future debugging

### Profile Enhancement

- [ ] Test each existing profile with 5-10 representative films and analyze:
 - Which strategies find the most results?
 - Are publication weights actually improving relevant results?
 - Do date ranges need adjustment per profile?
- [ ] Refine the experimental labor-history profile based on test results
- [x] Create a "[[profile testing worksheet]]" to systematically evaluate each profile
- [ ] Add more nuanced weights to early-cinema profile (currently most pubs weighted the same)

### Search Strategy Optimization

- [ ] Analyze which strategies consistently return 0 results and consider removing/refining
- [ ] Add more OCR variant handling to `lib/utils.js` based on common Lantern errors
- [ ] Expand known stars/remakes data in `utils.js`
- [ ] Add author name variations beyond the current hardcoded ones
- [ ] Consider moving known stars and other configurable lists out of `utils` and making it easier for users to set their own (config through CLI?)

## 🖥️ Desktop App Prototyping
### MVP Features

- [x] Simple GUI for CSV file selection (no more command line for basic users!)
- [x] Progress bar for long-running searches
- [x] Basic results viewer (formatted nicer than raw JSON)
- [x] Profile selector dropdown
- [ ] "Stop" button for interrupting searches

### Technical Decisions

- [ ] Design data flow between Node.js core and GUI
- [ ] Plan for packaging/distribution (start with just Mac? Windows too?)
- [ ] Consider how to handle Node.js dependency for non-technical users

## 📊 Learning from Results (Feedback Loop)
### Results Analysis System

- [ ] Build a script to analyze all JSON outputs and find:
 - Most common publications per era
 - Which search strategies work best for which types of films
 - Average scores by content type
- [ ] Create a "treasure tracker" that identifies best finds to understand what makes them valuable
- [ ] Export findings to improve profiles and weights

### Semi-Automated Improvements

- [ ] Log searches that find 0 results with their strategies
- [ ] Track publication frequency to suggest weight adjustments
- [ ] Identify films that get very few results and analyze why
- [ ] Build a "profile performance dashboard" showing success rates

## 🌟 Quality of Life Improvements
### Better Output Options

- [ ] Add markdown report generation (started this in `saveResults`!)
- [ ] Create a "highlights only" output with just the treasures
- [ ] Add CSV export for quantitative analysis
- [ ] Generate citation-ready bibliography format

### Error Handling & Resilience

- [ ] Add better recovery from network timeouts
- [ ] Implement the interim saves properly (currently untested)
- [ ] Add a resume capability for interrupted corpus runs
- [ ] Better error messages when Lantern is down

### Documentation & Examples

- [ ] Create the promised `EXAMPLES.md` with real use cases
- [ ] Add screenshots of sample outputs to README
- [ ] Write a "Quick Wins" guide showing how to get great results fast
- [ ] Document the treasure detection algorithm

## 🚀 Future Features (Lower Priority)
### Advanced Search Capabilities

- [ ] Implement pagination to get more results (currently limited to first page - but be careful, some searches have tens of thousands of results)
- [ ] Add parallel search execution? (carefully, respecting rate limits)
- [ ] Create a "deep dive" mode that follows citations/references
- [ ] Add cross-film analysis (finding connections between films)

### Integration Features

- [ ] Zotero export format
- [ ] Direct Internet Archive full page viewing
- [ ] Integration with other MHDL tools/APIs
 - Use MHDL API to query what's held in the library for improvements
 - Use IA API for ??? something
- [ ] Export to timeline visualization tools

### Community Features

- [ ] Profile sharing hub/repository
- [ ] Crowdsourced publication pattern improvements
- [ ] Search strategy cookbook
- [ ] Success stories showcase

## 📝 Maintenance & Architecture
### Code Quality

- [ ] Add the mentioned unit tests for strategy generation
- [ ] Refactor the main class - it's getting quite large
**- [ ] Move hardcoded values to configuration**
- [ ] Add TypeScript types for better IDE support?

### Performance

- [ ] Profile memory usage during large corpus runs
- [ ] Optimize deduplication algorithm
- [ ] Consider caching API responses
- [ ] Add configurable parallel processing?

## 💡 Research & Experimentation
### New Profile Ideas

- [ ] Create profiles for specific studios
- [ ] Era-specific profiles (pre-code, WWII, etc.)?
- [ ] Genre-specific profiles
- [ ] Create a "discovery mode" profile for exploratory research

### Algorithm Improvements

- [ ] Experiment with ML-based relevance scoring?
- [ ] Try fuzzy matching for publication names
- [ ] Test different scoring algorithms
- [ ] Consider term frequency analysis in full text