// ============================================================================
// Processing for Android (APDE / Processing 4 Android Mode)
// Smooth High-Density Running LED Board + Glowing Tamil Pedestal LED Text
// Controls:
//   - TAP screen        : Switch / Generate Exclusive Vibrant LED Design
//   - DRAG left / right : Adjust Running LED Speed smoothly
// ============================================================================

class LedNode {
  float rx, ry;       // Reference coordinates (1280 x 720)
  float sx, sy;       // Precomputed screen coordinates
  int strokeId;       // Stroke group ID (1..57 = Sculpture & Pedestal, 58+ = Tamil LED Text)
  float strokeT;      // Normalized progress (0..1) inside its stroke/character
  float radialDist;   // Normalized distance from sculpture center
  float radialAngle;  // Angle (-PI..PI) from sculpture center

  LedNode(float rx, float ry, int strokeId, float strokeT) {
    this.rx = rx;
    this.ry = ry;
    this.strokeId = strokeId;
    this.strokeT = strokeT;
  }
}

ArrayList<LedNode> leds = new ArrayList<LedNode>();

// Reference canvas matching CSV coordinates
final float REF_W = 1280.0;
final float REF_H = 720.0;

// Dense evenly spaced LED pitch (smaller = more LEDs)
final float LED_SPACING = 3.6;
final float TEXT_LED_SPACING = 2.85;

// Tamil text displayed inside the bottom pedestal box
final String PEDESTAL_TAMIL_TEXT = "ஆதி விநாயகர் ரத்தினபுரி இலங்கை";

// Animation & interaction state
float headIndex = 0;
float runSpeed = 6.5;
float targetSpeed = 6.5;
float animTime = 0;
int designMode = 0;
final int TOTAL_DESIGNS = 8;

// Randomizer variables for Exclusive Procedural Designs
color[] customPalette = new color[4];
float randWaveFreq = 0.08;
float randAngleSpin = 2.0;
float randRadialFreq = 12.0;
int randSubMode = 0;
String currentDesignName = "1. Divine Golden Comet";

// Screen layout cache
float cachedW = -1;
float cachedH = -1;
float cachedScale = 1.0;

// Complete Embedded CSV Data (Strokes 1..57: Vinayagar Sculpture & Pedestal Box)
String[] csvRows = {
  "stroke_id,point_index,x,y",
  "1,0,614,6","1,1,586,24","1,2,556,48","1,3,526,78","1,4,506,112","1,5,548,96","1,6,584,90","1,7,614,88","1,8,644,90","1,9,680,96","1,10,714,112","1,11,696,78","1,12,668,48","1,13,640,24","1,14,614,6",
  "2,0,614,26","2,1,596,56","2,2,578,88","2,3,614,86","2,4,648,88","2,5,630,56","2,6,614,26",
  "3,0,613,58","3,1,608,63","3,2,613,68","3,3,618,63","3,4,613,58",
  "4,0,582,102","4,1,614,104","4,2,646,102",
  "5,0,580,115","5,1,614,117","5,2,648,115",
  "6,0,580,128","6,1,614,130","6,2,648,128",
  "7,0,506,112","7,1,474,114","7,2,450,136","7,3,440,168","7,4,448,196","7,5,474,210","7,6,506,208",
  "8,0,714,112","8,1,744,114","8,2,768,136","8,3,776,168","8,4,766,198","8,5,738,212","8,6,708,208",
  "9,0,544,156","9,1,564,148","9,2,586,158",
  "10,0,548,168","10,1,566,158","10,2,584,168","10,3,566,178","10,4,548,168",
  "11,0,566,164","11,1,562,168","11,2,566,172","11,3,570,168","11,4,566,164",
  "12,0,636,158","12,1,658,148","12,2,678,156",
  "13,0,638,168","13,1,656,158","13,2,674,168","13,3,656,178","13,4,638,168",
  "14,0,656,164","14,1,652,168","14,2,656,172","14,3,660,168","14,4,656,164",
  "15,0,554,216","15,1,570,212","15,2,584,234","15,3,594,262","15,4,590,274","15,5,572,254","15,6,556,230","15,7,554,216",
  "16,0,664,214","16,1,648,212","16,2,636,234","16,3,632,258","16,4,648,246","16,5,662,228","16,6,664,214",
  "17,0,594,222","17,1,594,268","17,2,584,314","17,3,576,354","17,4,584,384","17,5,610,400","17,6,644,396","17,7,672,372","17,8,684,344",
  "18,0,628,222","18,1,624,268","18,2,614,310","18,3,612,342","18,4,624,354","18,5,642,344","18,6,652,316","18,7,654,294",
  "19,0,676,264","19,1,658,272","19,2,654,290","19,3,668,306","19,4,688,304","19,5,698,286","19,6,690,268","19,7,676,264",
  "20,0,506,222","20,1,468,238","20,2,442,276","20,3,428,324","20,4,430,362","20,5,452,380","20,6,478,382",
  "21,0,496,272","21,1,490,306",
  "22,0,454,342","22,1,472,378",
  "23,0,464,336","23,1,482,374",
  "24,0,480,328","24,1,478,314","24,2,502,306","24,3,526,312","24,4,544,314","24,5,544,326","24,6,520,332","24,7,480,328",
  "25,0,484,334","25,1,484,376","25,2,494,384","25,3,496,334","25,4,506,334","25,5,506,386","25,6,516,384","25,7,518,334","25,8,528,334","25,9,528,374",
  "26,0,706,222","26,1,746,240","26,2,776,284","26,3,790,334","26,4,786,372","26,5,762,384","26,6,732,374",
  "27,0,754,334","27,1,734,372",
  "28,0,744,328","28,1,724,366",
  "29,0,738,326","29,1,684,302","29,2,668,308","29,3,724,336","29,4,664,318","29,5,658,328","29,6,718,348","29,7,664,338","29,8,666,348","29,9,722,362",
  "30,0,476,388","30,1,476,422","30,2,504,456","30,3,564,480","30,4,642,480","30,5,706,460","30,6,742,424","30,7,746,384",
  "31,0,486,424","31,1,434,444","31,2,408,480","31,3,412,518","31,4,444,538","31,5,512,532","31,6,572,514",
  "32,0,738,424","32,1,792,442","32,2,834,474","32,3,846,512","32,4,828,536","32,5,768,538","32,6,698,524",
  "33,0,552,478","33,1,574,502",
  "34,0,564,492","34,1,546,526","34,2,554,548","34,3,572,554","34,4,606,536","34,5,620,514","34,6,596,496",
  "35,0,676,478","35,1,698,504",
  "36,0,664,494","36,1,636,522","36,2,632,554","36,3,654,568","36,4,686,562","36,5,704,536","36,6,692,506",
  "37,0,430,534","37,1,418,554","37,2,432,574","37,3,518,586","37,4,628,590","37,5,748,586","37,6,832,572","37,7,844,550","37,8,832,534",
  "38,0,418,572","38,1,406,592","38,2,422,604","38,3,526,610","38,4,634,612","38,5,754,608","38,6,846,598","38,7,852,584","38,8,836,568",
  "39,0,288,304","39,1,264,312","39,2,246,344","39,3,228,404","39,4,214,474","39,5,214,538","39,6,220,566",
  "40,0,288,304","40,1,314,312","40,2,334,344","40,3,354,404","40,4,368,474","40,5,366,538","40,6,358,566",
  "41,0,290,394","41,1,270,404","41,2,268,426","41,3,288,438","41,4,310,426","41,5,310,404","41,6,290,394",
  "42,0,282,348","42,1,290,376","42,2,298,348",
  "43,0,224,496","43,1,198,520","43,2,202,558","43,3,232,576","43,4,282,574",
  "44,0,356,496","44,1,382,520","44,2,378,558","44,3,348,576","44,4,296,574",
  "45,0,216,572","45,1,198,592","45,2,234,602","45,3,292,604","45,4,354,602","45,5,386,592","45,6,364,572",
  "46,0,872,286","46,1,886,268","46,2,930,264","46,3,974,268","46,4,986,286","46,5,956,294","46,6,904,294","46,7,872,286",
  "47,0,872,286","47,1,872,534","47,2,864,594","47,3,896,604","47,4,958,604","47,5,992,594","47,6,984,534","47,7,986,286",
  "48,0,872,514","48,1,918,522","48,2,984,502",
  "49,0,872,534","49,1,922,542","49,2,984,522",
  "50,0,888,376","50,1,904,352","50,2,932,348","50,3,956,360","50,4,966,384",
  "51,0,914,384","51,1,914,422","51,2,934,444","51,3,954,448","51,4,952,434","51,5,932,418","51,6,934,386",
  "52,0,158,568","52,1,64,628","52,2,1198,628","52,3,1102,568",
  "53,0,158,568","53,1,218,568",
  "54,0,365,568","54,1,418,568",
  "55,0,838,568","55,1,876,568",
  "56,0,982,568","56,1,1102,568",
  "57,0,64,628","57,1,68,709","57,2,1194,709","57,3,1198,628"
};

void settings() {
  fullScreen();
}

void setup() {
  orientation(LANDSCAPE);
  frameRate(60);
  noStroke();
  buildSmoothLedBoard(csvRows);
  randomizeExclusiveDesign();
  updateDesignTitle();
}

// Catmull-Rom spline evaluation for silky-smooth curves
float catmullRom(float p0, float p1, float p2, float p3, float t, float tension) {
  float t2 = t * t;
  float t3 = t2 * t;
  float m1 = tension * (p2 - p0);
  float m2 = tension * (p3 - p1);
  return (2 * t3 - 3 * t2 + 1) * p1 +
         (t3 - 2 * t2 + t) * m1 +
         (-2 * t3 + 3 * t2) * p2 +
         (t3 - t2) * m2;
}

void buildSmoothLedBoard(String[] rows) {
  leds.clear();

  // 1. Group raw CSV rows by stroke_id
  ArrayList<ArrayList<PVector>> strokes = new ArrayList<ArrayList<PVector>>();
  ArrayList<Integer> strokeIds = new ArrayList<Integer>();

  int currentId = -999;
  ArrayList<PVector> currentPts = null;

  for (int i = 1; i < rows.length; i++) {
    String line = trim(rows[i]);
    if (line.length() == 0) continue;
    String[] parts = split(line, ',');
    if (parts.length < 4) continue;

    int sid = int(parts[0]);
    float x = float(parts[2]);
    float y = float(parts[3]);

    if (sid != currentId) {
      currentId = sid;
      currentPts = new ArrayList<PVector>();
      strokes.add(currentPts);
      strokeIds.add(sid);
    }
    currentPts.add(new PVector(x, y));
  }

  // 2. Subdivide each stroke smoothly with Catmull-Rom interpolation + uniform EVB LED pitch
  for (int sIdx = 0; sIdx < strokes.size(); sIdx++) {
    ArrayList<PVector> pts = strokes.get(sIdx);
    int sid = strokeIds.get(sIdx);
    int n = pts.size();
    if (n == 0) continue;

    if (n == 1) {
      leds.add(new LedNode(pts.get(0).x, pts.get(0).y, sid, 0.0));
      continue;
    }

    ArrayList<PVector> smoothPoly = new ArrayList<PVector>();
    smoothPoly.add(pts.get(0).copy());

    float tension = (sid >= 52) ? 0.18 : 0.42;

    for (int i = 0; i < n - 1; i++) {
      PVector p0 = (i == 0) ? pts.get(0) : pts.get(i - 1);
      PVector p1 = pts.get(i);
      PVector p2 = pts.get(i + 1);
      PVector p3 = (i + 2 < n) ? pts.get(i + 2) : pts.get(n - 1);

      int subSteps = 10;
      for (int k = 1; k <= subSteps; k++) {
        float t = (float) k / (float) subSteps;
        float sx = catmullRom(p0.x, p1.x, p2.x, p3.x, t, tension);
        float sy = catmullRom(p0.y, p1.y, p2.y, p3.y, t, tension);
        smoothPoly.add(new PVector(sx, sy));
      }
    }

    // Resample smoothPoly into exact evenly spaced physical LED bulbs
    ArrayList<PVector> strokeLeds = new ArrayList<PVector>();
    strokeLeds.add(smoothPoly.get(0));
    float accumDist = 0;

    for (int i = 1; i < smoothPoly.size(); i++) {
      PVector a = smoothPoly.get(i - 1);
      PVector b = smoothPoly.get(i);
      float segLen = dist(a.x, a.y, b.x, b.y);
      if (segLen < 0.0001) continue;

      float pos = LED_SPACING - accumDist;
      while (pos <= segLen) {
        float t = pos / segLen;
        strokeLeds.add(new PVector(lerp(a.x, b.x, t), lerp(a.y, b.y, t)));
        pos += LED_SPACING;
      }
      accumDist = segLen - (pos - LED_SPACING);
    }

    int count = strokeLeds.size();
    for (int i = 0; i < count; i++) {
      PVector p = strokeLeds.get(i);
      float st = (count > 1) ? (float) i / (float) (count - 1) : 0.0;
      leds.add(new LedNode(p.x, p.y, sid, st));
    }
  }

  // 3. Render crisp Tamil text inside the bottom pedestal box (x=631, y=668) as LED nodes
  addGlowingTamilTextLeds(PEDESTAL_TAMIL_TEXT, 631.0, 667.0, 58);

  // 4. Compute radial metadata centered on Lord Vinayagar (614, 340)
  float cx = 614.0;
  float cy = 340.0;
  float maxR = 620.0;
  for (LedNode node : leds) {
    float dx = node.rx - cx;
    float dy = node.ry - cy;
    node.radialDist = constrain(sqrt(dx * dx + dy * dy) / maxR, 0.0, 1.2);
    node.radialAngle = atan2(dy, dx);
  }
}

// Renders Tamil text into an offscreen buffer and converts glyph strokes into EVB LedNodes
void addGlowingTamilTextLeds(String label, float centerX, float centerY, int baseStrokeId) {
  int bufW = 1120;
  int bufH = 96;
  PGraphics pg = createGraphics(bufW, bufH);
  pg.beginDraw();
  pg.background(0);

  // Select best available Tamil font on Android / Desktop
  PFont tamilFont = createTamilFont(44);
  pg.textFont(tamilFont);
  pg.textSize(44);
  pg.textAlign(CENTER, CENTER);

  // Slight stroke thickening so fine Tamil loops stay crisp on the LED matrix
  pg.fill(255);
  pg.stroke(255);
  pg.strokeWeight(0.9);
  pg.text(label, bufW * 0.5, bufH * 0.48);
  pg.endDraw();
  pg.loadPixels();

  float originX = centerX - bufW * 0.5;
  float originY = centerY - bufH * 0.5;

  // Scan left-to-right so sequential comet chases smoothly across every Tamil letter
  int currentClusterId = baseStrokeId;
  boolean prevColLit = false;
  int startIdx = leds.size();

  for (float gx = 10; gx < bufW - 10; gx += TEXT_LED_SPACING) {
    boolean colHasLit = false;

    for (float gy = 6; gy < bufH - 6; gy += TEXT_LED_SPACING) {
      int px = constrain(round(gx), 0, bufW - 1);
      int py = constrain(round(gy), 0, bufH - 1);
      int col = pg.pixels[py * bufW + px];
      float lum = (col >> 16) & 0xFF;

      if (lum > 118) {
        colHasLit = true;
        float rx = originX + gx;
        float ry = originY + gy;
        // Keep strictly inside the pedestal front rectangle (y = 634..702)
        if (ry >= 634 && ry <= 702 && rx >= 80 && rx <= 1182) {
          leds.add(new LedNode(rx, ry, currentClusterId, 0.0));
        }
      }
    }

    // Increment cluster ID between individual letters/words for Stroke Symphony mode
    if (!colHasLit && prevColLit) {
      currentClusterId++;
    }
    prevColLit = colHasLit;
  }

  // Assign normalized strokeT (0..1) across the text LEDs
  int addedCount = leds.size() - startIdx;
  if (addedCount > 1) {
    for (int i = 0; i < addedCount; i++) {
      leds.get(startIdx + i).strokeT = (float) i / (float) (addedCount - 1);
    }
  }
}

PFont createTamilFont(float sizePx) {
  String[] preferred = {
    "Noto Sans Tamil",
    "Noto Serif Tamil",
    "Nirmala UI",
    "Latha",
    "Tamil MN",
    "SansSerif"
  };
  String[] available = PFont.list();
  if (available != null) {
    for (String cand : preferred) {
      for (String f : available) {
        if (f.equalsIgnoreCase(cand)) {
          return createFont(f, sizePx, true);
        }
      }
    }
  }
  return createFont("SansSerif", sizePx, true);
}

void updateScreenCoordinates() {
  if (width == cachedW && height == cachedH) return;
  cachedW = width;
  cachedH = height;

  cachedScale = min(width / REF_W, height / REF_H) * 0.94;
  float offsetX = (width - REF_W * cachedScale) * 0.5;
  float offsetY = (height - REF_H * cachedScale) * 0.5;

  for (LedNode node : leds) {
    node.sx = offsetX + node.rx * cachedScale;
    node.sy = offsetY + node.ry * cachedScale;
  }
}

void randomizeExclusiveDesign() {
  float baseHue = random(360);
  int harmony = int(random(4));

  for (int i = 0; i < 4; i++) {
    float h = baseHue;
    if (harmony == 0) {
      // Triadic vibrant neon
      h = (baseHue + i * 115 + random(-12, 12)) % 360;
    } else if (harmony == 1) {
      // Split-complementary jewel tones
      float[] offsets = {0, 32, 180, 212};
      h = (baseHue + offsets[i] + random(-10, 10)) % 360;
    } else if (harmony == 2) {
      // Fire & Electric Plasma
      float[] offsets = {0, 28, 52, 315};
      h = (baseHue + offsets[i]) % 360;
    } else {
      // Full Aurora Spectrum
      h = (baseHue + i * 85) % 360;
    }
    float sat = (i == 3) ? random(35, 75) : random(88, 100);
    float bri = random(94, 100);
    customPalette[i] = hsvToRgb(h, sat, bri);
  }

  randWaveFreq = random(0.035, 0.14);
  randAngleSpin = random(1.0, 5.0) * (random(1) > 0.5 ? 1 : -1);
  randRadialFreq = random(8.0, 22.0);
  randSubMode = int(random(3));
}

void updateDesignTitle() {
  String[] names = {
    "1. Divine Golden Comet",
    "2. Cyber Neon Plasma",
    "3. Temple Panchaloha",
    "4. Mandala Shockwave",
    "5. Twin Comet Collision",
    "6. Stroke Symphony",
    "7. Prism Rainbow + Twinkle",
    "8. Exclusive Random Remix"
  };
  currentDesignName = names[designMode % TOTAL_DESIGNS];
}

// Clean HSV to RGB helper (keeps global colorMode in RGB)
color hsvToRgb(float h, float s, float v) {
  h = ((h % 360) + 360) % 360;
  s = constrain(s, 0, 100) / 100.0;
  v = constrain(v, 0, 100) / 100.0;
  float c = v * s;
  float x = c * (1 - abs(((h / 60.0) % 2) - 1));
  float m = v - c;
  float r = 0, g = 0, b = 0;

  if (h < 60) { r = c; g = x; b = 0; }
  else if (h < 120) { r = x; g = c; b = 0; }
  else if (h < 180) { r = 0; g = c; b = x; }
  else if (h < 240) { r = 0; g = x; b = c; }
  else if (h < 300) { r = x; g = 0; b = c; }
  else { r = c; g = 0; b = x; }

  return color((r + m) * 255, (g + m) * 255, (b + m) * 255);
}

color lerpPalette(color[] pal, float t) {
  t = ((t % 1.0) + 1.0) % 1.0;
  float scaled = t * pal.length;
  int idx0 = int(scaled) % pal.length;
  int idx1 = (idx0 + 1) % pal.length;
  float frac = scaled - floor(scaled);
  // Smoothstep easing for ultra-smooth color blending
  frac = frac * frac * (3.0 - 2.0 * frac);
  return lerpColor(pal[idx0], pal[idx1], frac);
}

void draw() {
  updateScreenCoordinates();

  // Smoothly ease speed changes
  runSpeed = lerp(runSpeed, targetSpeed, 0.14);
  animTime += 0.045 * (runSpeed / 6.5);

  // Deep matte PCB board background
  blendMode(BLEND);
  background(4, 5, 10);

  int total = leds.size();
  if (total == 0) return;

  headIndex += runSpeed * 1.35;
  if (headIndex >= total + 220) {
    headIndex = 0;
  }

  float baseCore = max(2.2, 3.1 * cachedScale);
  float baseGlow = max(6.5, 10.5 * cachedScale);

  // Pass 1: Subtle unlit dark diode sockets so full silhouette & text are faintly visible
  fill(20, 24, 34, 190);
  for (int i = 0; i < total; i++) {
    LedNode n = leds.get(i);
    float dScale = (n.strokeId >= 58) ? 0.82 : 1.0;
    ellipse(n.sx, n.sy, baseCore * 0.85 * dScale, baseCore * 0.85 * dScale);
  }

  // Pass 2: Additive luminous LED glow + bright diode cores
  blendMode(ADD);

  for (int i = 0; i < total; i++) {
    LedNode n = leds.get(i);
    boolean isTextLed = (n.strokeId >= 58);
    float dScale = isTextLed ? 0.82 : 1.0;

    color c = color(255, 255, 255);
    float intensity = 0.0;
    float sizeBoost = 1.0;

    if (designMode == 0) {
      // DESIGN 1: Smooth Sequential Golden Comet + Ember Sparkles
      float d = headIndex - i;
      if (d >= 0) {
        if (d < 70) {
          float u = 1.0 - (d / 70.0);
          u = u * u;
          c = lerpColor(color(255, 145, 25), color(255, 252, 220), u);
          intensity = 0.58 + 0.42 * u;
          sizeBoost = 1.0 + 0.6 * u;
        } else {
          float shimmer = 0.88 + 0.12 * sin(animTime * 3.5 + i * 0.08);
          c = lerpColor(color(255, 232, 175), color(255, 255, 255), 0.72);
          intensity = (isTextLed ? 0.88 : 0.78) * shimmer;
        }
      }

    } else if (designMode == 1) {
      // DESIGN 2: Cyber Neon Plasma (Electric Cyan / Magenta / Violet)
      float wave = sin(i * 0.055 - animTime * 4.2) * 0.5 + 0.5;
      float ripple = cos(n.radialDist * 10.0 - animTime * 3.0) * 0.5 + 0.5;
      float mixT = (wave * 0.65 + ripple * 0.35 + animTime * 0.12);
      color[] neon = {
        color(0, 245, 255),
        color(140, 60, 255),
        color(255, 20, 175),
        color(40, 140, 255)
      };
      c = lerpPalette(neon, mixT);
      intensity = (isTextLed ? 0.45 : 0.28) + 0.72 * pow(wave, 1.4);
      sizeBoost = 0.9 + 0.42 * wave;

    } else if (designMode == 2) {
      // DESIGN 3: Temple Panchaloha (Gold, Kumkum Vermilion, Emerald, Camphor White)
      float flow = i * 0.045 - animTime * 3.4;
      float pulse = sin(flow) * 0.5 + 0.5;
      color[] temple = {
        color(255, 195, 30),   // Sacred Gold
        color(255, 45, 25),    // Kumkum Vermilion
        color(15, 235, 125),   // Peacock Emerald
        color(255, 245, 200)   // Camphor Flame White
      };
      c = lerpPalette(temple, flow * 0.18 + n.strokeId * 0.07);
      intensity = (isTextLed ? 0.48 : 0.35) + 0.65 * pulse;
      sizeBoost = 0.95 + 0.35 * pulse;

    } else if (designMode == 3) {
      // DESIGN 4: Mandala Radial Shockwave expanding from Vinayagar's Center
      float ring = sin(n.radialDist * 16.0 - animTime * 5.0 + sin(n.radialAngle * 4.0) * 0.6);
      float glow = constrain((ring + 0.25) / 1.25, 0.0, 1.0);
      color[] mandala = {
        color(255, 215, 50),
        color(255, 70, 150),
        color(50, 230, 255),
        color(255, 255, 255)
      };
      c = lerpPalette(mandala, n.radialDist * 1.4 - animTime * 0.25 + n.radialAngle / TWO_PI);
      intensity = (isTextLed ? 0.34 : 0.18) + 0.82 * (glow * glow);
      sizeBoost = 0.85 + 0.5 * glow;

    } else if (designMode == 4) {
      // DESIGN 5: Twin High-Speed Bi-Directional Comets
      float p1 = (animTime * 340.0) % total;
      float p2 = total - p1;
      float d1 = min(abs(i - p1), total - abs(i - p1));
      float d2 = min(abs(i - p2), total - abs(i - p2));

      float b1 = constrain(1.0 - d1 / 120.0, 0.0, 1.0);
      float b2 = constrain(1.0 - d2 / 120.0, 0.0, 1.0);
      b1 = b1 * b1;
      b2 = b2 * b2;

      color c1 = color(0, 255, 210);
      color c2 = color(255, 165, 20);
      if (b1 + b2 > 0.01) {
        c = lerpColor(c1, c2, b2 / (b1 + b2 + 0.0001));
        if (b1 > 0.7 && b2 > 0.7) c = color(255, 255, 255);
      } else if (isTextLed) {
        c = color(180, 230, 255);
      }
      intensity = constrain((isTextLed ? 0.32 : 0.15) + max(b1, b2) * 0.85, 0.0, 1.0);
      sizeBoost = 0.9 + 0.55 * max(b1, b2);

    } else if (designMode == 5) {
      // DESIGN 6: Anatomical Stroke Symphony (Phased per stroke & Tamil letter cluster)
      float phase = n.strokeId * 0.55 - animTime * 3.2 + n.strokeT * 2.5;
      float w = sin(phase) * 0.5 + 0.5;
      color[] symph = {
        color(255, 190, 40),
        color(255, 65, 110),
        color(80, 180, 255),
        color(80, 255, 170)
      };
      c = lerpPalette(symph, n.strokeId * 0.13 + animTime * 0.1);
      intensity = (isTextLed ? 0.42 : 0.25) + 0.75 * (w * w);
      sizeBoost = 0.9 + 0.38 * w;

    } else if (designMode == 6) {
      // DESIGN 7: Smooth HSV Prism Rainbow + Diamond Starlight Twinkle
      float hue = (i * 0.28 - animTime * 85.0 + n.rx * 0.15) % 360;
      c = hsvToRgb(hue, 92, 100);
      float twinkle = sin(i * 19.73 + animTime * 11.0);
      if (twinkle > 0.965) {
        c = color(255, 255, 255);
        intensity = 1.0;
        sizeBoost = 1.55;
      } else {
        intensity = 0.76 + 0.22 * sin(i * 0.06 - animTime * 4.0);
      }

    } else {
      // DESIGN 8: Exclusive Procedural Random Remix
      float spatial = 0;
      if (randSubMode == 0) {
        spatial = i * randWaveFreq - animTime * 4.2 + sin(n.radialAngle * randAngleSpin) * 1.4;
      } else if (randSubMode == 1) {
        spatial = n.radialDist * randRadialFreq - animTime * 4.5 + n.radialAngle * randAngleSpin;
      } else {
        spatial = (n.rx * 0.015 + n.ry * 0.015) - animTime * 4.0 + sin(i * randWaveFreq);
      }
      float wave = sin(spatial) * 0.5 + 0.5;
      c = lerpPalette(customPalette, spatial * 0.16 + animTime * 0.14);

      float spark = sin(i * 23.17 + animTime * 9.5);
      if (spark > 0.975) {
        c = color(255, 255, 255);
        intensity = 1.0;
        sizeBoost = 1.55;
      } else {
        intensity = (isTextLed ? 0.40 : 0.24) + 0.76 * pow(wave, 1.35);
        sizeBoost = 0.88 + 0.45 * wave;
      }
    }

    if (intensity > 0.02) {
      float r = red(c);
      float g = green(c);
      float b = blue(c);

      float coreDia = baseCore * dScale * sizeBoost;
      float glowDia = baseGlow * dScale * sizeBoost;

      // Soft outer optical bloom
      fill(r, g, b, 52 * intensity);
      ellipse(n.sx, n.sy, glowDia, glowDia);

      // Bright inner LED diode
      fill(r, g, b, 235 * intensity);
      ellipse(n.sx, n.sy, coreDia, coreDia);

      // Hot white center highlight at peak intensity
      if (intensity > 0.82) {
        fill(255, 255, 255, 195 * ((intensity - 0.82) / 0.18));
        ellipse(n.sx, n.sy, coreDia * 0.58, coreDia * 0.58);
      }
    }
  }

  // Restore standard blending for clean HUD overlay
  blendMode(BLEND);
  drawHud(total);
}

void drawHud(int totalLeds) {
  float hudH = max(32, height * 0.052);
  fill(10, 13, 22, 185);
  rect(0, height - hudH, width, hudH);

  fill(220, 230, 248, 220);
  textAlign(LEFT, CENTER);
  textSize(max(13, hudH * 0.42));
  text(
    "EVB LEDs: " + totalLeds +
    "   |   " + currentDesignName +
    "   |   Speed: " + nf(runSpeed, 1, 1) + "x" +
    "   (Tap: Exclusive Design  •  Swipe: Speed)",
    18, height - hudH * 0.5
  );
}

// Track tap vs horizontal speed drag
float pressX = 0;
float pressY = 0;
float startSpeed = 6.5;
boolean dragged = false;

void mousePressed() {
  pressX = mouseX;
  pressY = mouseY;
  startSpeed = targetSpeed;
  dragged = false;
}

void mouseDragged() {
  float dx = mouseX - pressX;
  if (abs(dx) > 14) {
    dragged = true;
    targetSpeed = constrain(startSpeed + (dx / width) * 18.0, 1.0, 22.0);
  }
}

void mouseReleased() {
  if (!dragged) {
    if (designMode == TOTAL_DESIGNS - 1 && random(1) < 0.65) {
      randomizeExclusiveDesign();
    } else {
      designMode = (designMode + 1) % TOTAL_DESIGNS;
      if (designMode == TOTAL_DESIGNS - 1) {
        randomizeExclusiveDesign();
      }
      if (designMode == 0) {
        headIndex = 0;
      }
    }
    updateDesignTitle();
  }
}
