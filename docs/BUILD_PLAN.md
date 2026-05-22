# BUILD_PLAN.md

# 4 Haftalık MVP Yapı Planı

## 🎯 Hedef

Excel'den veri seçen, AI tarafından içgörü üretilen ve PowerPoint sunuşu oluşturan tam işlevsel add-in.

**Başarı Kriterleri:**
- ✅ E2E süresi: <15 saniye
- ✅ 8-10 profesyonel slayt
- ✅ Insight accuracy: >85%
- ✅ Error rate: <1%

---

## 📅 Hafta 1: Backend Altyapısı + Insight Engine

### Hedefler
- Node.js + Express kurulumu
- API endpoints (analyze, jobs)
- Insight extraction logic
- Fallback rules engine

### İş Listesi

**Gün 1-2: Altyapı Setup**
```bash
# Backend kurulumu
npm init -y
npm install express typescript dotenv cors
npm install -D @types/express ts-node

# Klasör yapısı
mkdir -p backend/src/{api,services,models,utils}
mkdir -p backend/tests
```

**Gün 3-4: Insight Engine**
- [ ] Dataset model oluştur
- [ ] Variance detector: `(actual - forecast) / forecast > 2%`
- [ ] Trend analyzer: `CAGR calculation + 3+ period detection`
- [ ] Anomaly detector: `z-score > 2`
- [ ] Driver ranking: `Group by dimension, rank by %`

**Gün 5: API Endpoints**
- [ ] POST /api/v1/analyze → Return insights
- [ ] GET /api/v1/health → Status check
- [ ] Error handling middleware
- [ ] Request validation

**Gün 6-7: Testing + Deployment**
- [ ] Unit tests (Jest)
- [ ] Docker setup
- [ ] Deploy to Azure (draft)

### Deliverables
- ✅ Backend running on localhost:3000
- ✅ Analyze endpoint returns 5-10 insights in <1s
- ✅ Fallback rules engine tested
- ✅ README with API examples

---

## 📅 Hafta 2: Excel Add-in + Frontend

### Hedefler
- Excel Taskpane UI
- Data extraction via Office.js
- Config panel
- API integration

### İş Listesi

**Gün 1-2: Manifest + Setup**
- [ ] manifest.xml oluştur
- [ ] React + TypeScript setup
- [ ] Office.js imports

**Gün 3-4: Components**
- [ ] DataRangeSelector component
- [ ] ConfigPanel component (template, tone, depth)
- [ ] InsightsPreview component
- [ ] Styling (Office UI Fabric compat)

**Gün 5: Office.js Integration**
- [ ] Select range → getSelectedRange()
- [ ] Extract data → range.values
- [ ] Send to backend → API call
- [ ] Display results

**Gün 6-7: Polish + Test**
- [ ] Error handling
- [ ] Loading states
- [ ] Office UI compliance
- [ ] Local testing

### Deliverables
- ✅ Excel add-in opens taskpane
- ✅ Select range → Preview data
- ✅ Call /api/v1/analyze → Show insights
- ✅ Config options working

---

## 📅 Hafta 3: AI Integration + PPTX Generation

### Hedefler
- OpenAI integration
- PPTX generation logic
- Chart engine
- /generate-deck endpoint

### İş Listesi

**Gün 1-2: AI Narrative Engine**
- [ ] OpenAI API setup
- [ ] System prompt + user prompt templates
- [ ] Response parsing (JSON)
- [ ] Fallback rule engine (already done Week 1)

**Gün 3-4: Chart Engine**
- [ ] Chart data preparation
- [ ] Waterfall chart logic (variance)
- [ ] Bar chart logic (drivers)
- [ ] Line chart logic (trends)

**Gün 5-6: PPTX Generation**
- [ ] pptxgen-js setup
- [ ] Slide templates:
  - Title slide
  - Executive summary
  - KPI cards
  - Variance analysis (with chart)
  - Driver breakdown
  - Conclusion
- [ ] Chart embedding
- [ ] Text + bullet formatting

**Gün 7: Endpoint + Async**
- [ ] POST /api/v1/generate-deck
- [ ] Bull.js job queue
- [ ] GET /api/v1/jobs/{jobId} → Status polling
- [ ] OneDrive save (Azure SDK)

### Deliverables
- ✅ /generate-deck returns jobId
- ✅ Polling returns progress
- ✅ PPTX file generated in <2s
- ✅ 8 slides with charts + narratives
- ✅ Opens in PowerPoint without errors

---

## 📅 Hafta 4: Testing + Deployment + Polish

### Hedefler
- Full E2E tests
- Performance optimization
- Production deployment
- Documentation

### İş Listesi

**Gün 1: E2E Testing**
- [ ] Select Excel range
- [ ] See insights preview
- [ ] Click "Generate"
- [ ] Wait for PPTX
- [ ] Download + open in PowerPoint
- [ ] Verify slide count (8)
- [ ] Verify charts render
- [ ] Verify narratives appear

**Gün 2-3: Performance**
- [ ] Measure extraction time (<500ms)
- [ ] Measure analysis time (<1s)
- [ ] Measure AI time (<5s)
- [ ] Measure PPTX generation (<2s)
- [ ] Cache insights (Redis, optional)

**Gün 4: Deployment**
- [ ] Backend → Azure App Service
- [ ] Frontend → Azure CDN
- [ ] Manifest signed + published
- [ ] Environment variables configured
- [ ] Monitoring set up (Application Insights)

**Gün 5-6: Documentation**
- [ ] README.md (user guide)
- [ ] API_SPEC.md (endpoint docs)
- [ ] ARCHITECTURE.md (tech design)
- [ ] Build instructions
- [ ] Troubleshooting guide

**Gün 7: Buffer + Polish**
- [ ] Bug fixes
- [ ] UX improvements
- [ ] Error message refinement
- [ ] Logo/branding

### Deliverables
- ✅ MVP live at production URL
- ✅ Add-in installable from manifest
- ✅ Full documentation
- ✅ All tests passing
- ✅ <1% error rate

---

## 🔑 Kritik Başarı Faktörleri

### Technical
- **Data Extraction**: Must handle 50K+ rows without timeout
- **Insight Quality**: Variance/Trend detection >85% accurate
- **PPTX Generation**: No corruption, opens in PowerPoint
- **Fallback**: Works when OpenAI API is down

### User Experience
- **Total Time**: <15 seconds from select to download
- **Error Handling**: Clear messages, no silent failures
- **Configuration**: Sensible defaults (tone, depth, template)

### Reliability
- **Uptime**: 99%+ for MVP
- **Logging**: All errors logged with context
- **Monitoring**: Real-time alerts on failures

---

## 📊 Resource Allocation (2-person team)

### Person A: Backend Engineer
- Weeks 1-2: API, Insight Engine, Database
- Week 3: PPTX generation, OpenAI integration
- Week 4: Testing, deployment

### Person B: Frontend Engineer
- Week 1: Research, design review
- Week 2: Excel Add-in, UI components
- Week 3: Integration, testing
- Week 4: Polish, UX refinement

### Collaboration Points
- Daily standups (15 min)
- Weekly architecture review
- Shared error tracking (Sentry)
- Shared testing checklist

---

## 🚀 Launch Checklist

**Week 1 Completion:**
- [ ] Backend localhost:3000 running
- [ ] /api/v1/analyze working
- [ ] Fallback rules tested

**Week 2 Completion:**
- [ ] Excel add-in opens
- [ ] DataRangeSelector working
- [ ] API calls working

**Week 3 Completion:**
- [ ] /generate-deck endpoint working
- [ ] PPTX files generating
- [ ] 8 slides rendering

**Week 4 Completion:**
- [ ] E2E tested
- [ ] Performance targets met
- [ ] Deployed to production
- [ ] Documentation complete

---

## 📈 Post-MVP Roadmap

**Month 2: Power Features**
- [ ] Sync engine (Excel ↔ PowerPoint)
- [ ] Template customization
- [ ] Data refresh on schedule
- [ ] Multi-language support (TR, EN, ES)

**Month 3: Enterprise**
- [ ] Multi-user collaboration
- [ ] Admin dashboard
- [ ] Team workspaces
- [ ] Audit logs

**Month 4+: Scale**
- [ ] Tableau/Salesforce integration
- [ ] Custom calculations
- [ ] Scenario planning
- [ ] Mobile app

---

## 💡 Tips for Success

1. **Get MVP working first, perfect later**
   - Use default branding, minimal styling
   - Focus on functionality over design
   - Iterate based on user feedback

2. **Test frequently**
   - Test with real Excel data by end of Week 2
   - Test PPTX opening in real PowerPoint by end of Week 3
   - Get user feedback early (Week 4)

3. **Automate everything**
   - Docker setup by end of Week 1
   - CI/CD pipeline by end of Week 2
   - Automated tests before Week 4

4. **Monitor performance**
   - Add timing logs to every endpoint
   - Profile PPTX generation
   - Use APM (Application Performance Monitoring)

5. **Plan for failures**
   - OpenAI API timeout → Use fallback (Week 3)
   - Database error → Log & retry
   - PPTX corruption → Validate before save

---

**Başlamaya hazır mısın? Hafta 1 Gün 1'den başla:** `npm init -y`
