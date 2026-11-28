# 🔍 ArgusSiteSentinel — Senior Tech Lead Code Review & Improvements

> [!IMPORTANT]
> Yeh review aapke poore Next.js codebase ko read-only mode me padhkar banaya gaya hai. Project ki kisi bhi existing file ko modify nahi kiya gaya hai. Har suggestion ke saath **purana code** aur **complete copy-paste ready improved code** (Hindi comments ke saath) diya gaya hai.

---

## 1. 📊 Project Summary

**ArgusSiteSentinel** ek Next.js 16 (App Router) + TypeScript + MongoDB (Mongoose 9) par bana Website aur API Monitoring platform hai. Isme users Projects create kar sakte hain, Website/API endpoints register kar sakte hain, scheduled ya manual HTTP checks chala kar response time aur status code store kar sakte hain, 3 consecutive failures par automatic Incident create/resolve hote hain, aur Dashboard, Response Time chart, Uptime analytics aur Incident timeline dekh sakte hain.

**Overall Quality**: Core monitoring workflow (Mongoose schemas, `AbortController` timeout, `redirect: "manual"`, `ipaddr.js` SSRF helper, aur `IncidentHistory` timeline) ek achha foundation hai. Lekin production ya assignment evaluation ke hisab se abhi **Auth/IDOR protection missing hai**, **Cron lock me ek critical typo bug (`ownerToker`) hai**, **SSRF save-time check aur DNS rebinding protection adhuri hai**, **Public Status Page (`/status/[slug]`) aur `/history` + `/settings` pages missing/empty hain**, aur **analytics components me N+1 waterfall loop** hai.

---

## 2. ✅ Feature Checklist Table

| Category | Feature | Status | File / Location |
| :--- | :--- | :---: | :--- |
| **Management** | Website / API endpoint register karna | ✅ Done | [src/app/(main)/monitors/new/page.tsx](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/(main)/monitors/new/page.tsx), [src/app/api/monitors/route.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/api/monitors/route.ts) |
| **Management** | Name, URL, description aur monitoring type store karna | ⚠️ Partial | [src/models/Monitor.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/models/Monitor.ts#L24-L52) (`name`, `url`, `type` hain; monitor level par `description` missing hai) |
| **Management** | Monitoring enable / disable karna | ⚠️ Partial | [src/app/(main)/monitors/[id]/edit/page.tsx](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/(main)/monitors/%5Bid%5D/edit/page.tsx#L386-L405), [src/app/api/monitors/[id]/route.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/api/monitors/%5Bid%5D/route.ts#L280-L296) (`enabled: false` par `status: "paused"` sync nahi hota) |
| **Management** | Supported values me monitoring interval configure karna | ✅ Done | [src/models/Monitor.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/models/Monitor.ts#L53-L60), [src/app/api/monitors/route.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/api/monitors/route.ts#L124-L134) (`300..1800` sec) |
| **Management** | Save karne se pehle URL validate karna (SSRF सहित) | ⚠️ Partial | [src/app/api/monitors/route.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/api/monitors/route.ts#L84-L112) (sirf syntax check hai; `validateMonitorTarget` save/edit par call nahi hota) |
| **Management** | Endpoints ko projects ya groups me organize karna | ⚠️ Partial | [src/models/Project.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/models/Project.ts), [src/app/(main)/projects/page.tsx](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/(main)/projects/page.tsx) (Projects hain; Groups aur project re-assignment missing hai) |
| **Availability** | Registered endpoints par periodic HTTP requests bhejna | ⚠️ Partial | [src/app/api/cron/monitor-check/route.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/api/cron/monitor-check/route.ts) (sirf `POST` handler hai; `vercel.json` / scheduler config missing hai) |
| **Availability** | Response status codes aur response times record karna | ✅ Done | [src/lib/monitoring/health-check.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/lib/monitoring/health-check.ts#L49-L60), [src/models/CheckResult.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/models/CheckResult.ts) |
| **Availability** | Configured conditions par success/fail mark aur store karna | ✅ Done | [src/lib/monitoring/health-check.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/lib/monitoring/health-check.ts#L35-L60), [src/lib/monitoring/run-monitor-check.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/lib/monitoring/run-monitor-check.ts#L33-L39) |
| **Availability** | Endpoint down aur recovery detect karna | ✅ Done | [src/lib/monitoring/run-monitor-check.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/lib/monitoring/run-monitor-check.ts#L41-L49), [src/lib/monitoring/incident-manager.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/lib/monitoring/incident-manager.ts#L44-L102) |
| **Analytics** | Recent check results dikhana | ⚠️ Partial | [src/components/monitors/CheckHistory.tsx](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/components/monitors/CheckHistory.tsx) (monitor details par hai, lekin global [src/app/(main)/history/page.tsx](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/(main)/history/page.tsx) khali file hai) |
| **Analytics** | Response-time charts dikhana | ⚠️ Partial | [src/components/monitors/ResponseTimeChart.tsx](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/components/monitors/ResponseTimeChart.tsx) (monitor details par hai, Dashboard par missing hai) |
| **Analytics** | Selected period ka uptime % aur success/fail counts | ✅ Done | [src/components/monitors/UptimeAnalytics.tsx](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/components/monitors/UptimeAnalytics.tsx#L165-L189), [src/app/api/dashboard/route.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/api/dashboard/route.ts#L61-L131) |
| **Analytics** | Longest recorded downtime dikhana | ❌ Missing | — (Kahin calculate ya display nahi ho raha) |
| **Analytics** | Endpoint aur date range ke hisab se history filter karna | ⚠️ Partial | [src/app/api/check-results/route.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/api/check-results/route.ts#L6-L43) (`monitorId` filter hai; backend `from`/`to` date range filter missing hai) |
| **Incidents** | Down par incident create, start time, recovery resolve | ✅ Done | [src/lib/monitoring/incident-manager.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/lib/monitoring/incident-manager.ts), [src/models/Incident.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/models/Incident.ts) |
| **Incidents** | Incident duration dikhana | ❌ Missing | [src/app/(main)/incidents/[id]/page.tsx](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/(main)/incidents/%5Bid%5D/page.tsx#L306-L316) (sirf timestamps dikhte hain, duration compute nahi hota) |
| **Incidents** | Users incident descriptions aur updates add kar sakein | ⚠️ Partial | [src/app/api/incidents/[id]/route.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/api/incidents/%5Bid%5D/route.ts), [src/app/api/incidents/[id]/history/route.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/api/incidents/%5Bid%5D/history/route.ts) (UI par description edit, `/incidents/new`, aur custom timeline update form/POST route missing hai) |
| **Incidents** | Incident history maintain karna | ✅ Done | [src/models/IncidentHistory.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/models/IncidentHistory.ts), [src/app/(main)/incidents/[id]/page.tsx](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/(main)/incidents/%5Bid%5D/page.tsx#L334-L387) |
| **Status Page** | Public status page (`/status/[slug]`), services status, incidents, uptime, shareable URL, customization | ❌ Missing | — (Koi public status route ya customization fields exist nahi karte) |
| **Dashboard** | Total, operational, unavailable endpoints & overall uptime | ✅ Done | [src/app/(main)/dashboard/page.tsx](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/(main)/dashboard/page.tsx), [src/app/api/dashboard/route.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/api/dashboard/route.ts) |
| **Dashboard** | Recent incidents | ✅ Done | [src/app/(main)/dashboard/page.tsx](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/(main)/dashboard/page.tsx#L663-L722) |
| **Dashboard** | Response-time trends | ❌ Missing | [src/app/api/dashboard/route.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/app/api/dashboard/route.ts#L90-L122) (sirf hourly check counts hain, latency trend nahi) |
| **Optional** | Custom expected status codes | ✅ Done | [src/models/Monitor.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/models/Monitor.ts#L67-L78) |
| **Optional** | Custom HTTP methods, Email alerts, Latency thresholds, AI summaries, Maintenance windows | ❌ Missing | [src/lib/monitoring/health-check.ts](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/lib/monitoring/health-check.ts#L43) (`GET` hardcoded hai; baaki optional features missing hain) |

---

## 3. 🔴 Critical Problems

### 1. `releaseCronLock` me Typo Bug (`ownerToker`) — Distributed Lock Toot Jata Hai
- 📍 **Kahan**: `src/lib/monitoring/cron-lock.ts` -> `releaseCronLock` (lines 59–64) aur `src/models/CronLock.ts`
- ❓ **Problem kya hai**: Function ke parameter aur `deleteOne` query object me `ownerToken` ke bajaye `ownerToker` likh diya gaya hai, jabki `CronLockSchema` me field ka naam `ownerToken` hai. Saath hi `CronLock` par `expiresAt` TTL index bhi nahi hai.
- ⚠️ **Kyu problem hai**: Mongoose ki default `strictQuery` setting query se unknown field `ownerToker` ko strip kar sakti hai. Agar Worker-1 slow chalne se lock 3 minute baad expire ho aur Worker-2 naya lock acquire kar le, to Worker-1 finish hote waqt `deleteOne({ _id: "monitor-check" })` chalakar **Worker-2 ka active lock delete kar dega**, jisse overlapping cron runs shuru ho jayenge.
- ⏱️ **Effort**: Low
- ❌ **Purana Code**:
```ts
// src/lib/monitoring/cron-lock.ts
export async function releaseCronLock(ownerToker: string) {
  await CronLock.deleteOne({
    _id: LOCK_ID,
    ownerToker,
  });
}
```
- ✅ **Improved Code**:
```ts
// src/models/CronLock.ts (isko replace/update karo)
import mongoose, { Schema, Model } from "mongoose";

export interface CronLockLook {
  _id: string;
  ownerToken: string;
  expiresAt: Date;
  createdAt: Date;
  updatedAt: Date;
}

const CronLockSchema = new Schema<CronLockLook>(
  {
    _id: {
      type: String,
      required: true,
    },
    ownerToken: {
      type: String,
      required: true,
    },
    expiresAt: {
      type: Date,
      required: true,
    },
  },
  {
    timestamps: true,
    versionKey: false,
  },
);

// Agar koi worker crash ho jaye to expired lock MongoDB apne aap clean kar dega
CronLockSchema.index({ expiresAt: 1 }, { expireAfterSeconds: 0 });

const CronLock: Model<CronLockLook> =
  mongoose.models.CronLock ||
  mongoose.model<CronLockLook>("CronLock", CronLockSchema);

export default CronLock;
```
```ts
// src/lib/monitoring/cron-lock.ts (isko replace/update karo)
import { randomUUID } from "node:crypto";
import { CronLock } from "@/models";

const LOCK_ID = "monitor-check";
const LOCK_DURATION_MS = 3 * 60 * 1000;

// Cron job ke liye distributed lock acquire karna
export async function acquireCronLock(): Promise<string | null> {
  const ownerToken = randomUUID();
  const now = new Date();
  const expiresAt = new Date(now.getTime() + LOCK_DURATION_MS);

  try {
    // Pehle check karo agar lock pehle se hai par expire ho chuka hai
    const lock = await CronLock.findOneAndUpdate(
      {
        _id: LOCK_ID,
        expiresAt: { $lte: now },
      },
      {
        $set: {
          ownerToken,
          expiresAt,
        },
      },
      {
        new: true,
      },
    );

    if (lock) return ownerToken;

    // Agar lock document exist hi nahi karta to naya create karo
    await CronLock.create({
      _id: LOCK_ID,
      ownerToken,
      expiresAt,
    });

    return ownerToken;
  } catch (error) {
    // Duplicate key error (11000) ka matlab kisi aur worker ne abhi lock le liya
    const mongoError = error as { code?: number };
    if (mongoError.code === 11000) return null;

    throw error;
  }
}

// Long-running cron ke dauran lock ko renew karna (sirf sahi owner dwara)
export async function renewCronLock(ownerToken: string): Promise<boolean> {
  const result = await CronLock.updateOne(
    {
      _id: LOCK_ID,
      ownerToken,
      expiresAt: { $gt: new Date() },
    },
    {
      $set: {
        expiresAt: new Date(Date.now() + LOCK_DURATION_MS),
      },
    },
  );

  return result.modifiedCount === 1;
}

// Kaam khatam hone par sirf wahi worker lock release kare jo owner hai
export async function releaseCronLock(ownerToken: string): Promise<void> {
  await CronLock.deleteOne({
    _id: LOCK_ID,
    ownerToken,
  });
}
```
- 💬 **Improvement me kya badla**: `ownerToker` typo ko `ownerToken` se fix kiya gaya hai taaki sirf current owner hi lock delete kar sake. Saath hi `CronLock` model me `expiresAt` TTL index add kiya gaya hai taaki crashed process ka stale lock auto-clean ho jaye.

---

### 2. SSRF Protection Gaps: Save-Time Check Missing, DNS Rebinding (TOCTOU), aur Response Size Limit
- 📍 **Kahan**: `src/lib/monitoring/validateUrl.ts` (`validateMonitorTarget`, lines 15–74), `src/lib/monitoring/health-check.ts` (`performHealthCheck`, lines 16–83), `src/app/api/monitors/route.ts` (`POST`, lines 84–112), `src/app/api/monitors/[id]/route.ts` (`PATCH`, lines 143–183)
- ❓ **Problem kya hai**:
  1. `POST /api/monitors` aur `PATCH /api/monitors/[id]` me `validateMonitorTarget()` call nahi hota—internal IPs (`127.0.0.1`, `169.254.169.254`, `10.0.0.1`) DB me save ho sakte hain.
  2. `validateMonitorTarget()` me `dns.lookup()` ek baar IP check karta hai aur `fetch(url)` dobara alag DNS lookup karta hai (DNS Rebinding / TOCTOU).
  3. Trailing dot (`http://localhost./`) `hostname === "localhost"` check ko bypass karta hai, aur `fetch()` me response size limit nahi hai (agar target 500MB body bheje to server memory exhaust ho sakti hai).
- ⚠️ **Kyu problem hai**: Attacker 0-second TTL DNS record set karke validation ke waqt public IP dikha sakta hai aur millisecond baad `fetch()` ke waqt `169.254.169.254` (AWS/GCP metadata) ya internal services hit kara sakta hai. Big response body serverless function crash (OOM) kar sakti hai.
- ⏱️ **Effort**: High
- ❌ **Purana Code**:
```ts
// src/lib/monitoring/validateUrl.ts
const hostname = url.hostname.toLowerCase().replace(/^\[|\]$/, "");
if (hostname === "localhost" || hostname.endsWith(".localhost") || hostname.endsWith(".local") || hostname.endsWith(".internal")) { ... }
const addresses = ipaddr.isValid(hostname) ? [hostname] : (await lookup(hostname, { all: true })).map((record) => record.address);

// src/lib/monitoring/health-check.ts
const validation = await validateMonitorTarget(url);
// Yahan validation me DNS lookup hua, aur neeche fetch() dubara DNS lookup karega!
const response = await fetch(url, { method: "GET", redirect: "manual", signal: controller.signal, cache: "no-store" });
```
- ✅ **Improved Code**:
```ts
// src/lib/monitoring/validateUrl.ts (isko replace/update karo)
import { lookup } from "node:dns/promises";
import ipaddr from "ipaddr.js";

export interface ValidatedTarget {
  valid: boolean;
  message: string;
  resolvedIp?: string;
  family?: 4 | 6;
  normalizedUrl?: string;
}

// Kisi bhi IP string ko check karna ki wo public unicast IP hai ya nahi
function isPublicUnicastIp(rawIp: string): { safe: boolean; family?: 4 | 6 } {
  try {
    let parsed = ipaddr.parse(rawIp);

    // Agar IPv4-mapped IPv6 hai (jaise ::ffff:127.0.0.1) to andar ka IPv4 nikalo
    if (parsed.kind() === "ipv6" && (parsed as ipaddr.IPv6).isIPv4MappedAddress()) {
      parsed = (parsed as ipaddr.IPv6).toIPv4Address();
    }

    // Sirf global "unicast" IPs allow hongi (loopback, private, linkLocal, cgnat, unspecified sab block)
    if (parsed.range() !== "unicast") {
      return { safe: false };
    }

    return {
      safe: true,
      family: parsed.kind() === "ipv4" ? 4 : 6,
    };
  } catch {
    return { safe: false };
  }
}

export async function validateMonitorTarget(input: string): Promise<ValidatedTarget> {
  try {
    const trimmed = input.trim();
    if (!trimmed || trimmed.length > 2048) {
      return { valid: false, message: "Invalid or overly long URL" };
    }

    const url = new URL(trimmed);

    // Sirf HTTP aur HTTPS protocols allow karo
    if (url.protocol !== "http:" && url.protocol !== "https:") {
      return { valid: false, message: "Only HTTP and HTTPS URLs are allowed" };
    }

    // URL me embedded username:password block karo
    if (url.username || url.password) {
      return { valid: false, message: "Credentials in URL are not allowed" };
    }

    // Brackets aur trailing dots (e.g. localhost.) hata kar normalize karo
    const hostname = url.hostname.toLowerCase().replace(/^\[|\]$/g, "").replace(/\.+$/, "");
    if (!hostname) {
      return { valid: false, message: "Invalid hostname" };
    }

    // Local, internal aur metadata hostnames seedha block karo
    if (
      hostname === "localhost" ||
      hostname.endsWith(".localhost") ||
      hostname.endsWith(".local") ||
      hostname.endsWith(".internal") ||
      hostname === "metadata.google.internal"
    ) {
      return { valid: false, message: "Local and internal hostnames are not allowed" };
    }

    // Agar hostname khud ek IP hai (URL parser decimal/hex/octal IPv4 ko pehle hi normalize kar deta hai)
    if (ipaddr.isValid(hostname)) {
      const check = isPublicUnicastIp(hostname);
      if (!check.safe) {
        return { valid: false, message: "Private or reserved IP addresses are not allowed" };
      }
      return {
        valid: true,
        message: "Monitor target is valid",
        resolvedIp: hostname,
        family: check.family,
        normalizedUrl: url.toString(),
      };
    }

    // DNS resolve karke SAARI returned IPs validate karo (IPv4 + IPv6)
    const records = await lookup(hostname, { all: true });
    if (records.length === 0) {
      return { valid: false, message: "Hostname could not be resolved" };
    }

    let chosenIp: string | undefined;
    let chosenFamily: 4 | 6 | undefined;

    for (const record of records) {
      const check = isPublicUnicastIp(record.address);
      if (!check.safe) {
        return {
          valid: false,
          message: "Hostname resolves to a private or reserved IP address",
        };
      }
      if (!chosenIp) {
        chosenIp = record.address;
        chosenFamily = check.family;
      }
    }

    return {
      valid: true,
      message: "Monitor target is valid",
      resolvedIp: chosenIp,
      family: chosenFamily,
      normalizedUrl: url.toString(),
    };
  } catch {
    return {
      valid: false,
      message: "Invalid URL or hostname",
    };
  }
}
```
```ts
// src/lib/monitoring/health-check.ts (isko replace/update karo)
import http from "node:http";
import https from "node:https";
import { validateMonitorTarget } from "./validateUrl";

export type HttpMethod = "GET" | "HEAD" | "POST";

export interface HealthCheckResult {
  status: "success" | "failure";
  statusCode: number | null;
  responseTime: number;
  errorMessage: string | null;
}

interface HealthCheckOptions {
  url: string;
  timeout: number;
  method?: HttpMethod;
  expectedStatusCodes?: number[];
  maxRedirects?: number;
}

// Response body ko 1 MB par cap karna taaki server memory full na ho
const MAX_RESPONSE_BYTES = 1024 * 1024;

// Pinned IP par direct HTTP/HTTPS request bhejna taaki DNS Rebinding (TOCTOU) na ho sake
function requestWithPinnedIp(
  targetUrl: URL,
  pinnedIp: string,
  family: 4 | 6,
  method: HttpMethod,
  timeoutMs: number,
): Promise<{ statusCode: number; locationHeader?: string }> {
  return new Promise((resolve, reject) => {
    const isHttps = targetUrl.protocol === "https:";
    const client = isHttps ? https : http;
    const defaultPort = isHttps ? 443 : 80;
    const port = targetUrl.port ? Number(targetUrl.port) : defaultPort;

    const req = client.request(
      {
        host: pinnedIp,
        port,
        family,
        path: `${targetUrl.pathname}${targetUrl.search}`,
        method,
        timeout: timeoutMs,
        // HTTPS certificate validation ke liye original hostname (SNI) bhejna zaroori hai
        ...(isHttps ? { servername: targetUrl.hostname } : {}),
        headers: {
          Host: targetUrl.host,
          "User-Agent": "ArgusSiteSentinel-Monitor/1.0",
          Accept: "*/*",
        },
      },
      (res) => {
        let receivedBytes = 0;

        res.on("data", (chunk: Buffer) => {
          receivedBytes += chunk.length;
          if (receivedBytes > MAX_RESPONSE_BYTES) {
            req.destroy(new Error("Response size limit exceeded (1MB)"));
          }
        });

        res.on("end", () => {
          const location = Array.isArray(res.headers.location)
            ? res.headers.location[0]
            : res.headers.location;

          resolve({
            statusCode: res.statusCode ?? 0,
            locationHeader: location,
          });
        });

        res.on("error", (err) => reject(err));
      },
    );

    req.on("timeout", () => {
      req.destroy(new Error("REQUEST_TIMEOUT"));
    });

    req.on("error", (err) => reject(err));
    req.end();
  });
}

export async function performHealthCheck({
  url,
  timeout,
  method = "GET",
  expectedStatusCodes = [200],
  maxRedirects = 3,
}: HealthCheckOptions): Promise<HealthCheckResult> {
  const startTime = Date.now();

  try {
    let currentUrlString = url;
    let redirectsFollowed = 0;

    while (true) {
      // Har hop (aur initial request) par SSRF + IP resolution validate karo
      const validation = await validateMonitorTarget(currentUrlString);

      if (!validation.valid || !validation.resolvedIp || !validation.family) {
        return {
          status: "failure",
          statusCode: null,
          responseTime: Date.now() - startTime,
          errorMessage: validation.message,
        };
      }

      const parsedUrl = new URL(currentUrlString);
      const remainingTimeout = Math.max(500, timeout - (Date.now() - startTime));

      const { statusCode, locationHeader } = await requestWithPinnedIp(
        parsedUrl,
        validation.resolvedIp,
        validation.family,
        method,
        remainingTimeout,
      );

      // Agar redirect (3xx) hai aur expectedStatusCodes me nahi hai, to Location validate karke follow karo
      const isRedirect = [301, 302, 303, 307, 308].includes(statusCode);
      if (isRedirect && locationHeader && !expectedStatusCodes.includes(statusCode)) {
        if (redirectsFollowed >= maxRedirects) {
          return {
            status: "failure",
            statusCode,
            responseTime: Date.now() - startTime,
            errorMessage: "Too many redirects",
          };
        }

        currentUrlString = new URL(locationHeader, parsedUrl).toString();
        redirectsFollowed += 1;
        continue;
      }

      const responseTime = Date.now() - startTime;
      const isSuccess = expectedStatusCodes.includes(statusCode);

      return {
        status: isSuccess ? "success" : "failure",
        statusCode,
        responseTime,
        errorMessage: isSuccess ? null : `Unexpected HTTP status: ${statusCode}`,
      };
    }
  } catch (error) {
    let errorMessage = "Unknown health check error";
    if (error instanceof Error) {
      errorMessage =
        error.message === "REQUEST_TIMEOUT" ? "Request timed out" : error.message;
    }

    return {
      status: "failure",
      statusCode: null,
      responseTime: Date.now() - startTime,
      errorMessage,
    };
  }
}
```
- 💬 **Improvement me kya badla**: Ab `validateMonitorTarget` IPv4-mapped IPv6 aur trailing-dot hostnames ko bhi handle karta hai aur verified IP return karta hai. `health-check.ts` usi pinned IP par direct TCP/TLS connection banata hai (`Host` aur SNI `servername` ke saath), taaki DNS Rebinding bilkul impossible ho jaye, redirect hops ko bhi re-validate karta hai, aur response size ko 1 MB par cap karta hai. *(Note: `POST /api/monitors` aur `PATCH /api/monitors/[id]` me `validateMonitorTarget` call niche suggestion #4 aur Section 4 me shamil hai.)*

---

### 3. Authentication, Authorization (IDOR) aur Middleware Bilkul Missing Hai
- 📍 **Kahan**: Poora app (`src/middleware.ts` missing hai), [src/components/layout/Navbar.tsx](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/components/layout/Navbar.tsx#L78-L103), saare `/api/monitors/*`, `/api/projects/*`, `/api/incidents/*` routes
- ❓ **Problem kya hai**: Koi login, session verification, ya resource ownership check nahi hai. Navbar me sirf dummy "Admin Workspace" button hai.
- ⚠️ **Kyu problem hai**: Koi bhi anonymous user saare projects/monitors dekh, edit, delete kar sakta hai aur `POST /api/monitors/[id]/check` ko repeatedly call karke DoS/check-flooding kar sakta hai (IDOR + unauthenticated admin access).
- ⏱️ **Effort**: High
- ❌ **Purana Code**:
```ts
// src/app/api/projects/[id]/route.ts
const project = await Project.findById(id).lean();
// Koi userId ya session verification check nahi hai!
```
- ✅ **Improved Code**:
```ts
// NAYI FILE: src/lib/auth.ts
import { createHmac, randomBytes, scryptSync, timingSafeEqual } from "node:crypto";
import { cookies } from "next/headers";

export interface SessionPayload {
  userId: string;
  email: string;
  name: string;
  exp: number;
}

const SESSION_COOKIE_NAME = "argus_session";
const SESSION_TTL_SECONDS = 60 * 60 * 24 * 7; // 7 din

function getAuthSecret(): string {
  const secret = process.env.AUTH_SECRET;
  if (!secret || secret.length < 32) {
    throw new Error("AUTH_SECRET kam se kam 32 characters ka hona chahiye (.env.local me add karein)");
  }
  return secret;
}

// Password ko salt ke saath securely hash karna
export function hashPassword(password: string): string {
  const salt = randomBytes(16).toString("hex");
  const hash = scryptSync(password, salt, 64).toString("hex");
  return `${salt}:${hash}`;
}

// Stored hash se password verify karna (timing-safe)
export function verifyPassword(password: string, storedHash: string): boolean {
  const [salt, originalHex] = storedHash.split(":");
  if (!salt || !originalHex) return false;
  const candidate = scryptSync(password, salt, 64);
  const original = Buffer.from(originalHex, "hex");
  if (candidate.length !== original.length) return false;
  return timingSafeEqual(candidate, original);
}

// HMAC-SHA256 signed session token banana
export function signSessionToken(payload: Omit<SessionPayload, "exp">): string {
  const fullPayload: SessionPayload = {
    ...payload,
    exp: Math.floor(Date.now() / 1000) + SESSION_TTL_SECONDS,
  };
  const encoded = Buffer.from(JSON.stringify(fullPayload)).toString("base64url");
  const signature = createHmac("sha256", getAuthSecret())
    .update(encoded)
    .digest("base64url");
  return `${encoded}.${signature}`;
}

// Session token verify karna
export function verifySessionToken(token: string): SessionPayload | null {
  const parts = token.split(".");
  if (parts.length !== 2) return null;

  const [encoded, signature] = parts;
  const expectedSig = createHmac("sha256", getAuthSecret())
    .update(encoded)
    .digest("base64url");

  const sigBuf = Buffer.from(signature);
  const expectedBuf = Buffer.from(expectedSig);
  if (sigBuf.length !== expectedBuf.length || !timingSafeEqual(sigBuf, expectedBuf)) {
    return null;
  }

  try {
    const decoded = JSON.parse(Buffer.from(encoded, "base64url").toString("utf8")) as SessionPayload;
    if (!decoded.userId || decoded.exp < Math.floor(Date.now() / 1000)) {
      return null;
    }
    return decoded;
  } catch {
    return null;
  }
}

// Server Components aur Route Handlers me current user nikalna
export async function getCurrentSession(): Promise<SessionPayload | null> {
  const cookieStore = await cookies();
  const token = cookieStore.get(SESSION_COOKIE_NAME)?.value;
  if (!token) return null;
  return verifySessionToken(token);
}
```
```ts
// NAYI FILE: src/middleware.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

const PUBLIC_PATHS = ["/login", "/register", "/status"];
const PUBLIC_API_PREFIXES = ["/api/auth/", "/api/cron/", "/api/status/"];

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  // Static files aur public paths ko bypass karo
  if (
    pathname.startsWith("/_next") ||
    pathname === "/favicon.ico" ||
    PUBLIC_PATHS.some((path) => pathname === path || pathname.startsWith(`${path}/`)) ||
    PUBLIC_API_PREFIXES.some((prefix) => pathname.startsWith(prefix))
  ) {
    return NextResponse.next();
  }

  const sessionCookie = request.cookies.get("argus_session")?.value;

  if (!sessionCookie) {
    if (pathname.startsWith("/api/")) {
      return NextResponse.json(
        { success: false, message: "Authentication required" },
        { status: 401 },
      );
    }
    const loginUrl = new URL("/login", request.url);
    loginUrl.searchParams.set("redirect", pathname);
    return NextResponse.redirect(loginUrl);
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/((?!_next/static|_next/image|favicon.ico|.*\\.png$|.*\\.svg$).*)"],
};
```
```ts
// Ownership / IDOR check pattern (har private Route Handler me use karein, jaise src/app/api/projects/[id]/route.ts)
const session = await getCurrentSession();
if (!session) {
  return NextResponse.json({ success: false, message: "Unauthorized" }, { status: 401 });
}

// Project model me `userId: { type: Schema.Types.ObjectId, ref: "User", required: true, index: true }` add karke:
const project = await Project.findOne({ _id: id, userId: session.userId }).lean();
if (!project) {
  return NextResponse.json({ success: false, message: "Project not found" }, { status: 404 });
}
```
- 💬 **Improvement me kya badla**: Ek lightweight stateless HMAC session system aur Next.js `middleware.ts` ka complete blueprint diya gaya hai (bina kisi extra npm package ke), saath hi har API route par `session.userId` ke saath IDOR ownership check karne ka pattern dikhaya gaya hai taaki ek user doosre user ke monitors/projects access na kar sake.

---

### 4. `connectDB()` Missing in `POST /api/monitors` aur `DELETE /api/projects/[id]` + `db.ts` Typing
- 📍 **Kahan**: `src/app/api/monitors/route.ts` -> `POST` (line 38), `src/app/api/projects/[id]/route.ts` -> `DELETE` (line 86), `src/lib/db.ts` (lines 10–34)
- ❓ **Problem kya hai**: `POST /api/monitors` aur `DELETE /api/projects/[id]` me `await connectDB()` call nahi hai, jabki `src/lib/db.ts` me `bufferCommands: false` configured hai. Saath hi `db.ts` me `(global as any).mongoose` use hua hai.
- ⚠️ **Kyu problem hai**: Vercel serverless cold start par agar ye endpoints pehle hit honge to `Project.findById` / `Monitor.countDocuments` connection na hone ki wajah se seedha 500 error throw karke crash ho jayenge.
- ⏱️ **Effort**: Low
- ❌ **Purana Code**:
```ts
// src/lib/db.ts
let cached = (global as any).mongoose;
if (!cached) {
  cached = (global as any).mongoose = { connection: null, promise: null };
}

// src/app/api/monitors/route.ts
export async function POST(request: Request) {
  try {
    const body = await request.json(); // connectDB() aur try/catch missing!
```
- ✅ **Improved Code**:
```ts
// src/lib/db.ts (isko replace/update karo)
import mongoose from "mongoose";

interface MongooseCache {
  connection: typeof mongoose | null;
  promise: Promise<typeof mongoose> | null;
}

declare global {
  var mongooseCache: MongooseCache | undefined;
}

const cached: MongooseCache = globalThis.mongooseCache ?? {
  connection: null,
  promise: null,
};

globalThis.mongooseCache = cached;

// Serverless environment ke liye cached MongoDB connection return karna
async function connectDB(): Promise<typeof mongoose> {
  const mongoUri = process.env.MONGODB_URI;
  if (!mongoUri) {
    throw new Error("MONGODB_URI environment variable .env.local me set nahi hai");
  }

  if (cached.connection) {
    return cached.connection;
  }

  if (!cached.promise) {
    cached.promise = mongoose.connect(mongoUri, {
      bufferCommands: false,
      maxPoolSize: 10, // Serverless cold starts me connection flood rokne ke liye
      serverSelectionTimeoutMS: 5000,
    });
  }

  try {
    cached.connection = await cached.promise;
  } catch (error) {
    cached.promise = null;
    throw error;
  }

  return cached.connection;
}

export default connectDB;
```
```ts
// src/app/api/monitors/route.ts (isko replace/update karo)
import connectDB from "@/lib/db";
import mongoose from "mongoose";
import { NextRequest, NextResponse } from "next/server";
import { Project, Monitor } from "@/models";
import { validateMonitorTarget } from "@/lib/monitoring/validateUrl";
import { createMonitorSchema } from "@/lib/validations/monitor";

export async function GET(request: NextRequest) {
  try {
    await connectDB();

    const { searchParams } = new URL(request.url);
    const page = Math.max(1, Number(searchParams.get("page") || 1));
    const limit = Math.min(100, Math.max(1, Number(searchParams.get("limit") || 50)));
    const skip = (page - 1) * limit;

    const [monitors, total] = await Promise.all([
      Monitor.find()
        .populate("projectId", "name slug")
        .sort({ createdAt: -1 })
        .skip(skip)
        .limit(limit)
        .lean(),
      Monitor.countDocuments(),
    ]);

    return NextResponse.json(
      {
        success: true,
        count: monitors.length,
        pagination: { total, page, limit, totalPages: Math.ceil(total / limit) },
        data: monitors,
      },
      { status: 200 },
    );
  } catch (error) {
    console.error("GET Monitors Error:", error);
    return NextResponse.json(
      { success: false, message: "Failed to fetch monitors" },
      { status: 500 },
    );
  }
}

export async function POST(request: NextRequest) {
  try {
    await connectDB();

    let rawBody: unknown;
    try {
      rawBody = await request.json();
    } catch {
      return NextResponse.json(
        { success: false, message: "Invalid JSON body" },
        { status: 400 },
      );
    }

    // Shared Zod schema se saare fields validate karo
    const parsed = createMonitorSchema.safeParse(rawBody);
    if (!parsed.success) {
      return NextResponse.json(
        {
          success: false,
          message: parsed.error.issues[0]?.message ?? "Invalid monitor input",
        },
        { status: 400 },
      );
    }

    const input = parsed.data;

    if (!mongoose.Types.ObjectId.isValid(input.projectId)) {
      return NextResponse.json(
        { success: false, message: "Invalid project ID." },
        { status: 400 },
      );
    }

    // Save karne se pehle SSRF aur DNS validation run karo
    const ssrfCheck = await validateMonitorTarget(input.url);
    if (!ssrfCheck.valid || !ssrfCheck.normalizedUrl) {
      return NextResponse.json(
        { success: false, message: ssrfCheck.message },
        { status: 400 },
      );
    }

    const project = await Project.findById(input.projectId).lean();
    if (!project) {
      return NextResponse.json(
        { success: false, message: "Project not found." },
        { status: 404 },
      );
    }

    if (!project.isActive) {
      return NextResponse.json(
        { success: false, message: "Cannot add a monitor to an inactive project." },
        { status: 400 },
      );
    }

    const monitor = await Monitor.create({
      projectId: input.projectId,
      name: input.name,
      description: input.description,
      url: ssrfCheck.normalizedUrl,
      type: input.type,
      method: input.method,
      interval: input.interval,
      timeout: input.timeout,
      expectedStatusCodes: [...new Set(input.expectedStatusCodes)],
      responseTimeThresholdMs: input.responseTimeThresholdMs,
      status: "operational",
      enabled: true,
      failureCount: 0,
      nextCheckAt: new Date(),
      lastCheckedAt: null,
      lastResponseTime: null,
    });

    return NextResponse.json(
      {
        success: true,
        message: "Monitor created successfully.",
        data: monitor,
      },
      { status: 201 },
    );
  } catch (error) {
    console.error("CREATE MONITOR ERROR:", error);

    if (error instanceof mongoose.Error.ValidationError) {
      return NextResponse.json(
        { success: false, message: error.message },
        { status: 400 },
      );
    }

    return NextResponse.json(
      { success: false, message: "Failed to create monitor." },
      { status: 500 },
    );
  }
}
```
- 💬 **Improvement me kya badla**: `db.ts` se `any` hatakar proper `globalThis` typing aur connection pool limit lagayi gayi hai. `POST /api/monitors` me `connectDB()`, safe `request.json()` parsing, Zod schema validation, aur save-time `validateMonitorTarget()` SSRF check add kiya gaya hai. (`DELETE /api/projects/[id]` ka `connectDB()` fix Section 4 item #6 me shamil hai.)

---

### 5. Cron vs Manual Check Race Condition, Sequential Timeout aur Vercel Cron Mismatch
- 📍 **Kahan**: `src/app/api/cron/monitor-check/route.ts` (lines 11–131), `src/lib/monitoring/run-monitor-check.ts` (lines 9–83), `src/app/api/monitors/[id]/check/route.ts` (lines 7–39)
- ❓ **Problem kya hai**:
  1. Cron endpoint sirf `POST` accept karta hai aur project me `vercel.json` nahi hai (Vercel Cron `GET` bhejta hai).
  2. 50 monitors ek loop me **sequentially** run hote hain (10 slow monitors = 100s+ -> Vercel Hobby 10s / Pro 60s timeout par function beech me kill hoga).
  3. `POST /api/monitors/[id]/check` koi per-monitor lock check nahi karta, aur `runMonitorCheck` read-modify-write (`monitor.failureCount += 1; await monitor.save()`) karta hai.
  4. `CRON_SECRET` comparison plain `!==` se hai (timing-unsafe), aur manual check route `"Invalid monitor ID"` par 400 ke bajaye 500 status return karta hai.
- ⚠️ **Kyu problem hai**: Cron aur manual check same monitor par saath chalne se duplicate `CheckResult` entries aur `failureCount` overwrite race condition hoti hai. Sequential execution timeout hone par `finally` block nahi chalta aur lock 3 min ke liye stuck ho jata hai.
- ⏱️ **Effort**: Medium
- ❌ **Purana Code**:
```ts
// src/app/api/cron/monitor-check/route.ts
if (authorization !== `Bearer ${cronSecret}`) { ... }
for (const monitor of monitors) {
  const result = await runMonitorCheck(monitor._id.toString()); // Sequential!
}

// src/app/api/monitors/[id]/check/route.ts
const status = message === "Monitor not found" ? 404 : message === "Monitor is disabled" ? 409 : 500;
```
- ✅ **Improved Code**:
```json
// NAYI FILE: vercel.json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "crons": [
    {
      "path": "/api/cron/monitor-check",
      "schedule": "*/5 * * * *"
    }
  ]
}
```
```ts
// src/lib/monitoring/run-monitor-check.ts (isko replace/update karo)
import mongoose from "mongoose";
import connectDB from "../db";
import { CheckResult, Monitor } from "@/models";
import { performHealthCheck } from "./health-check";
import { manageMonitorIncident } from "./incident-manager";

const MONITOR_LOCK_MS = 60 * 1000;

export class MonitorCheckError extends Error {
  statusCode: number;
  constructor(message: string, statusCode: number) {
    super(message);
    this.statusCode = statusCode;
  }
}

export async function runMonitorCheck(monitorId: string) {
  await connectDB();

  if (!mongoose.Types.ObjectId.isValid(monitorId)) {
    throw new MonitorCheckError("Invalid monitor ID", 400);
  }

  const now = new Date();
  const lockExpiry = new Date(now.getTime() + MONITOR_LOCK_MS);

  // Atomic per-monitor lock: taaki cron aur manual check ek hi monitor par overlap na hon
  const lockedMonitor = await Monitor.findOneAndUpdate(
    {
      _id: monitorId,
      enabled: true,
      $or: [{ lockedUntil: null }, { lockedUntil: { $lte: now } }],
    },
    {
      $set: { lockedUntil: lockExpiry },
    },
    { new: true },
  );

  if (!lockedMonitor) {
    const existing = await Monitor.findById(monitorId).select("enabled lockedUntil").lean();
    if (!existing) {
      throw new MonitorCheckError("Monitor not found", 404);
    }
    if (!existing.enabled) {
      throw new MonitorCheckError("Monitor is disabled", 409);
    }
    throw new MonitorCheckError("Monitor check is already in progress", 409);
  }

  try {
    // Maintenance window active ho to incident/alert suppress kar sakte hain
    const inMaintenance =
      lockedMonitor.maintenanceStartAt &&
      lockedMonitor.maintenanceEndAt &&
      now >= lockedMonitor.maintenanceStartAt &&
      now <= lockedMonitor.maintenanceEndAt;

    const result = await performHealthCheck({
      url: lockedMonitor.url,
      timeout: lockedMonitor.timeout,
      method: lockedMonitor.method ?? "GET",
      expectedStatusCodes: lockedMonitor.expectedStatusCodes,
    });

    const isSlow =
      result.status === "success" &&
      typeof lockedMonitor.responseTimeThresholdMs === "number" &&
      result.responseTime > lockedMonitor.responseTimeThresholdMs;

    const checkResult = await CheckResult.create({
      monitorId: lockedMonitor._id,
      status: result.status,
      statusCode: result.statusCode,
      responseTime: result.responseTime,
      isSlow,
      errorMessage: result.errorMessage ?? undefined,
      checkedAt: new Date(),
    });

    const nextFailureCount =
      result.status === "success" ? 0 : lockedMonitor.failureCount + 1;

    // 3 consecutive failures ke baad hi monitor ko "down" mark karo (flapping rokne ke liye)
    const nextStatus =
      result.status === "success"
        ? "operational"
        : nextFailureCount >= 3
          ? "down"
          : lockedMonitor.status;

    // Jab pehli baar fail ho raha ho to downtime start timestamp track karo
    const downtimeStartedAt =
      result.status === "success"
        ? null
        : lockedMonitor.downtimeStartedAt ?? now;

    const updatedMonitor = await Monitor.findByIdAndUpdate(
      lockedMonitor._id,
      {
        $set: {
          failureCount: nextFailureCount,
          status: nextStatus,
          lastCheckedAt: new Date(),
          lastResponseTime: result.responseTime,
          nextCheckAt: new Date(Date.now() + lockedMonitor.interval * 1000),
          downtimeStartedAt,
        },
      },
      { new: true },
    );

    let incidentResult = null;
    let incidentError: string | null = null;

    if (!inMaintenance) {
      try {
        incidentResult = await manageMonitorIncident({
          monitorId: lockedMonitor._id.toString(),
          monitorStatus: nextStatus,
          errorMessage: result.errorMessage,
          startedAt: downtimeStartedAt ?? now,
        });
      } catch (error) {
        incidentError =
          error instanceof Error ? error.message : "Incident management failed";
        console.error("Incident Management Error:", {
          monitorId: lockedMonitor._id.toString(),
          error: incidentError,
        });
      }
    }

    return {
      monitorId: lockedMonitor._id,
      checkResult,
      monitorStatus: updatedMonitor?.status ?? nextStatus,
      failureCount: nextFailureCount,
      incidentResult,
      incidentError,
      inMaintenance: Boolean(inMaintenance),
    };
  } finally {
    // Check fail ho ya pass, hamesha per-monitor lock release karo
    await Monitor.updateOne(
      { _id: lockedMonitor._id, lockedUntil: lockExpiry },
      { $set: { lockedUntil: null } },
    );
  }
}
```
```ts
// src/app/api/cron/monitor-check/route.ts (isko replace/update karo)
import { timingSafeEqual } from "node:crypto";
import { NextResponse } from "next/server";
import connectDB from "@/lib/db";
import { Monitor } from "@/models";
import { runMonitorCheck } from "@/lib/monitoring/run-monitor-check";
import {
  acquireCronLock,
  releaseCronLock,
  renewCronLock,
} from "@/lib/monitoring/cron-lock";

// Vercel Pro par max 60s execution window (Hobby par 10s limit hoti hai)
export const maxDuration = 60;

const CONCURRENCY_LIMIT = 5;
const BATCH_SIZE = 20;

// Timing-safe secret comparison taaki timing attack na ho
function isAuthorizedCron(request: Request): boolean {
  const cronSecret = process.env.CRON_SECRET;
  const authorization = request.headers.get("authorization");
  if (!cronSecret || !authorization) return false;

  const expected = `Bearer ${cronSecret}`;
  const authBuf = Buffer.from(authorization);
  const expectedBuf = Buffer.from(expected);

  if (authBuf.length !== expectedBuf.length) return false;
  return timingSafeEqual(authBuf, expectedBuf);
}

async function handleCronExecution(request: Request) {
  let ownerToken: string | null = null;
  let heartbeat: ReturnType<typeof setInterval> | null = null;
  let lockLost = false;
  let heartbeatInProgress = false;
  const executionStartedAt = Date.now();

  try {
    if (!process.env.CRON_SECRET) {
      return NextResponse.json(
        { success: false, message: "Cron secret is not configured" },
        { status: 500 },
      );
    }

    if (!isAuthorizedCron(request)) {
      return NextResponse.json(
        { success: false, message: "Unauthorized" },
        { status: 401 },
      );
    }

    await connectDB();

    ownerToken = await acquireCronLock();
    if (!ownerToken) {
      return NextResponse.json(
        {
          success: true,
          message: "Monitoring is already running. Execution skipped.",
          skipped: true,
          durationMs: Date.now() - executionStartedAt,
        },
        { status: 200 },
      );
    }

    heartbeat = setInterval(async () => {
      if (heartbeatInProgress || lockLost || !ownerToken) return;
      heartbeatInProgress = true;
      try {
        const renewed = await renewCronLock(ownerToken);
        if (!renewed) {
          lockLost = true;
          console.error("Cron lock lost. Stopping monitoring execution.");
        }
      } catch (error) {
        lockLost = true;
        console.error("Cron lock renewal failed:", error);
      } finally {
        heartbeatInProgress = false;
      }
    }, 30_000);

    const now = new Date();
    // Sirf due aur unlocked enabled monitors fetch karo
    const monitors = await Monitor.find({
      enabled: true,
      $and: [
        { $or: [{ nextCheckAt: { $lte: now } }, { nextCheckAt: null }] },
        { $or: [{ lockedUntil: null }, { lockedUntil: { $lte: now } }] },
      ],
    })
      .select("_id")
      .sort({ nextCheckAt: 1 })
      .limit(BATCH_SIZE)
      .lean();

    const results: Array<{
      monitorId: unknown;
      success: boolean;
      incidentManagementSuccess?: boolean;
      incidentError?: string | null;
      error?: string;
    }> = [];

    // Bounded concurrency: ek baar me max 5 monitors parallel run karo
    for (let i = 0; i < monitors.length; i += CONCURRENCY_LIMIT) {
      if (lockLost) break;

      const chunk = monitors.slice(i, i + CONCURRENCY_LIMIT);
      const settled = await Promise.allSettled(
        chunk.map((m) => runMonitorCheck(m._id.toString())),
      );

      for (let j = 0; j < settled.length; j++) {
        const item = settled[j];
        const monitorId = chunk[j]._id;

        if (item.status === "fulfilled") {
          results.push({
            monitorId,
            success: true,
            incidentManagementSuccess: !item.value.incidentError,
            incidentError: item.value.incidentError,
          });
        } else {
          results.push({
            monitorId,
            success: false,
            error:
              item.reason instanceof Error
                ? item.reason.message
                : "Health check failed",
          });
        }
      }
    }

    return NextResponse.json({
      success: true,
      message: "Scheduled monitoring completed",
      total: monitors.length,
      successful: results.filter((r) => r.success).length,
      failed: results.filter((r) => !r.success).length,
      durationMs: Date.now() - executionStartedAt,
      results,
    });
  } catch (error) {
    console.error("Cron Monitoring Error:", error);
    return NextResponse.json(
      { success: false, message: "Scheduled monitoring failed" },
      { status: 500 },
    );
  } finally {
    if (heartbeat) clearInterval(heartbeat);
    if (ownerToken) {
      try {
        await releaseCronLock(ownerToken);
      } catch (error) {
        console.error("Cron lock release error:", error);
      }
    }
  }
}

// Vercel Cron GET request bhejta hai, jabki external cron POST bhi bhej sakta hai
export async function GET(request: Request) {
  return handleCronExecution(request);
}

export async function POST(request: Request) {
  return handleCronExecution(request);
}
```
```ts
// src/app/api/monitors/[id]/check/route.ts (isko replace/update karo)
import { NextResponse } from "next/server";
import { MonitorCheckError, runMonitorCheck } from "@/lib/monitoring/run-monitor-check";

type RouteContext = { params: Promise<{ id: string }> };

export async function POST(_request: Request, { params }: RouteContext) {
  try {
    const { id } = await params;
    const result = await runMonitorCheck(id);

    return NextResponse.json({
      success: true,
      message: "Monitor check complete",
      data: result,
    });
  } catch (error) {
    if (error instanceof MonitorCheckError) {
      return NextResponse.json(
        { success: false, message: error.message },
        { status: error.statusCode },
      );
    }

    console.error("Manual Monitor Check Error:", error);
    return NextResponse.json(
      { success: false, message: "Health check failed" },
      { status: 500 },
    );
  }
}
```
- 💬 **Improvement me kya badla**: Ab `Monitor` level par `lockedUntil` atomic lock hai taaki manual check aur cron kabhi overlap na hon. Cron me `GET` + `POST` + `vercel.json` + `Promise.allSettled` batching add ki gayi hai taaki function timeout na ho, aur `timingSafeEqual` se `CRON_SECRET` verify hota hai.

---

### 6. Duplicate Active Incidents Bug + Standalone MongoDB Transaction Crash
- 📍 **Kahan**: `src/models/Incident.ts` (lines 70–79), `src/lib/monitoring/incident-manager.ts` (`manageMonitorIncident`, lines 11–140)
- ❓ **Problem kya hai**:
  1. `incident-manager.ts` line 118 par `mongoError.code === 11000 && mongoError.keyPattern?.monitorId` handle kiya gaya hai, par `Incident.ts` me **partial unique index define hi nahi hai** (wo `catch` block dead code hai).
  2. `session.withTransaction()` local standalone MongoDB par crash hota hai kyunki MongoDB transactions sirf Replica Set/Atlas par chalti hain.
  3. Manual incident (`POST /api/incidents`) ko agla successful cron check auto-resolve kar sakta hai, aur auto-incident ka `startedAt` 1st failure ke bajaye 3rd failure ka time record karta hai.
- ⚠️ **Kyu problem hai**: Concurrent failures par duplicate incidents ban sakte hain, aur evaluator agar local MongoDB par project test karega to har incident creation/update aur monitor delete 500 crash hoga.
- ⏱️ **Effort**: Medium
- ❌ **Purana Code**:
```ts
// src/models/Incident.ts
IncidentSchema.index({ monitorId: 1, startedAt: -1 });
IncidentSchema.index({ status: 1, startedAt: -1 });
// Active incident ke liye koi unique partial index nahi hai!

// src/lib/monitoring/incident-manager.ts
session = await mongoose.startSession();
await session.withTransaction(async () => { ... });
```
- ✅ **Improved Code**:
```ts
// src/models/Incident.ts (isko replace/update karo)
import mongoose, { Schema, Model, Types } from "mongoose";

export type IncidentStatus =
  | "investigating"
  | "identified"
  | "monitoring"
  | "resolved";
export type IncidentSeverity = "minor" | "major" | "critical";

export interface IncidentLook {
  monitorId: Types.ObjectId;
  title: string;
  description: string;
  status: IncidentStatus;
  severity: IncidentSeverity;
  isManual: boolean;
  startedAt: Date;
  resolvedAt?: Date | null;
  createdAt: Date;
  updatedAt: Date;
}

const IncidentSchema = new Schema<IncidentLook>(
  {
    monitorId: {
      type: Schema.Types.ObjectId,
      ref: "Monitor",
      required: [true, "Monitor ID is required"],
      index: true,
    },
    title: {
      type: String,
      required: [true, "Incident title is required"],
      trim: true,
      minlength: [3, "Title must be at least 3 characters"],
      maxlength: [150, "Title cannot exceed 150 characters"],
    },
    description: {
      type: String,
      required: [true, "Incident description is required"],
      trim: true,
      maxlength: [1000, "Description cannot exceed 1000 characters"],
    },
    severity: {
      type: String,
      enum: ["minor", "major", "critical"],
      default: "minor",
      required: true,
    },
    status: {
      type: String,
      enum: ["investigating", "identified", "monitoring", "resolved"],
      default: "investigating",
      required: true,
    },
    // Batata hai ki incident system ne auto-detect kiya ya user ne manually banaya
    isManual: {
      type: Boolean,
      default: false,
    },
    startedAt: {
      type: Date,
      default: Date.now,
      required: true,
    },
    resolvedAt: {
      type: Date,
      default: null,
    },
  },
  {
    timestamps: true,
    versionKey: false,
  },
);

// Ek monitor ke liye ek samay me sirf EK hi active (non-resolved) auto-incident ban sake
IncidentSchema.index(
  { monitorId: 1 },
  {
    unique: true,
    partialFilterExpression: {
      isManual: false,
      status: { $in: ["investigating", "identified", "monitoring"] },
    },
  },
);

IncidentSchema.index({ monitorId: 1, startedAt: -1 });
IncidentSchema.index({ status: 1, startedAt: -1 });
IncidentSchema.index({ severity: 1, startedAt: -1 });

const Incident: Model<IncidentLook> =
  mongoose.models.Incident ||
  mongoose.model<IncidentLook>("Incident", IncidentSchema);

export default Incident;
```
```ts
// NAYI FILE: src/lib/with-optional-transaction.ts
import mongoose from "mongoose";

// Replica Set par transaction chalayega; standalone local MongoDB par bina crash kiye normal fallback chalayega
export async function runWithOptionalTransaction<T>(
  work: (session: mongoose.ClientSession | null) => Promise<T>,
): Promise<T> {
  const session = await mongoose.startSession();
  try {
    let result!: T;
    await session.withTransaction(async () => {
      result = await work(session);
    });
    return result;
  } catch (error) {
    const err = error as { code?: number; message?: string };
    const isStandaloneError =
      err.code === 20 ||
      err.message?.includes("Transaction numbers are only allowed on a replica set");

    if (isStandaloneError) {
      return await work(null);
    }
    throw error;
  } finally {
    await session.endSession();
  }
}
```
```ts
// src/lib/monitoring/incident-manager.ts (isko replace/update karo)
import connectDB from "../db";
import { Incident, IncidentHistory, Monitor } from "@/models";
import { runWithOptionalTransaction } from "../with-optional-transaction";

interface IncidentManagerOptions {
  monitorId: string;
  monitorStatus: "operational" | "down" | "paused";
  errorMessage?: string | null;
  startedAt?: Date;
}

export async function manageMonitorIncident({
  monitorId,
  monitorStatus,
  errorMessage,
  startedAt = new Date(),
}: IncidentManagerOptions) {
  await connectDB();

  let action:
    | "incident_created"
    | "existing_incident"
    | "incident_resolved"
    | "no_action" = "no_action";
  let incidentId: string | null = null;

  try {
    await runWithOptionalTransaction(async (session) => {
      const monitorQuery = Monitor.findById(monitorId);
      const monitor = session ? await monitorQuery.session(session) : await monitorQuery;

      if (!monitor) {
        throw new Error("Monitor not found");
      }

      // Sirf auto-created open incidents check karo taaki manual incidents auto-resolve na hon
      const openQuery = Incident.findOne({
        monitorId: monitor._id,
        isManual: false,
        status: { $ne: "resolved" },
      });
      const openIncident = session ? await openQuery.session(session) : await openQuery;

      if (monitorStatus === "down") {
        if (openIncident) {
          action = "existing_incident";
          incidentId = openIncident._id.toString();
          return;
        }

        const [incident] = await Incident.create(
          [
            {
              monitorId: monitor._id,
              title: `${monitor.name} is down`,
              description: errorMessage || "Monitor failed consecutive health checks",
              severity: "critical",
              status: "investigating",
              isManual: false,
              startedAt,
            },
          ],
          session ? { session } : undefined,
        );

        await IncidentHistory.create(
          [
            {
              incidentId: incident._id,
              message:
                "Incident automatically created after consecutive health check failures.",
              status: "investigating",
            },
          ],
          session ? { session } : undefined,
        );

        action = "incident_created";
        incidentId = incident._id.toString();
        return;
      }

      if (monitorStatus === "operational" && openIncident) {
        openIncident.status = "resolved";
        openIncident.resolvedAt = new Date();
        await openIncident.save(session ? { session } : undefined);

        await IncidentHistory.create(
          [
            {
              incidentId: openIncident._id,
              message: "Monitor recovered. Service is operational again.",
              status: "resolved",
            },
          ],
          session ? { session } : undefined,
        );

        action = "incident_resolved";
        incidentId = openIncident._id.toString();
      }
    });

    const incident = incidentId ? await Incident.findById(incidentId).lean() : null;
    return { action, incident };
  } catch (error) {
    const mongoError = error as { code?: number; keyPattern?: Record<string, unknown> };

    if (mongoError.code === 11000 && mongoError.keyPattern?.monitorId) {
      const existingIncident = await Incident.findOne({
        monitorId,
        isManual: false,
        status: { $in: ["investigating", "identified", "monitoring"] },
      }).lean();

      if (existingIncident) {
        return {
          action: "existing_incident" as const,
          incident: existingIncident,
        };
      }
    }

    throw error;
  }
}
```
- 💬 **Improvement me kya badla**: `Incident` model par active auto-incidents ke liye partial unique index lagaya gaya hai taaki duplicate incidents DB level par block hon. `runWithOptionalTransaction` helper local standalone MongoDB par crash hone se bachata hai, aur `isManual` flag manual incidents ko auto-resolve hone se rokta hai.

---

### 7. Empty App Pages (`/history`, `/settings`) & Missing Public Status Pages (`/status/[slug]`)
- 📍 **Kahan**: `src/app/(main)/history/page.tsx` (0 bytes), `src/app/(main)/settings/page.tsx` (0 bytes), [src/components/layout/Sidebar.tsx](file:///c:/ai%20generated/website_monitoring_status_page_platform/src/components/layout/Sidebar.tsx#L30-L36), aur Public Status Page missing hai
- ❓ **Problem kya hai**: Sidebar ke 2 routes (`/history` aur `/settings`) empty files par point karte hain (click karne par Next.js error aayega). Saath hi problem statement ka core requirement **Public Status Pages (`/status/[slug]`)** missing hai.
- ⚠️ **Kyu problem hai**: Broken navigation aur missing public status page project ke core outcomes ko incomplete banate hain.
- ⏱️ **Effort**: Medium
- ❌ **Purana Code**:
```ts
// src/app/(main)/history/page.tsx
// (File bilkul empty hai — 0 bytes)

// src/app/(main)/settings/page.tsx
// (File bilkul empty hai — 0 bytes)
```
- ✅ **Improved Code**:
```ts
// NAYI FILE: src/app/api/status/[slug]/route.ts
import { NextResponse } from "next/server";
import connectDB from "@/lib/db";
import { CheckResult, Incident, Monitor, Project } from "@/models";

type RouteContext = { params: Promise<{ slug: string }> };

export async function GET(_request: Request, { params }: RouteContext) {
  try {
    await connectDB();
    const { slug } = await params;

    const project = await Project.findOne({
      slug: slug.toLowerCase().trim(),
      isActive: true,
      isPublic: true,
    })
      .select("name slug description statusPageTitle statusPageDescription")
      .lean();

    if (!project) {
      return NextResponse.json(
        { success: false, message: "Public status page not found" },
        { status: 404 },
      );
    }

    // DHYAN DEIN: Public status page par raw URL (jisme query API tokens ho sakte hain) ya internal errorMessage leak na karein!
    const monitors = await Monitor.find({ projectId: project._id })
      .select("_id name type status lastCheckedAt lastResponseTime")
      .sort({ name: 1 })
      .lean();

    const monitorIds = monitors.map((m) => m._id);
    const since30d = new Date(Date.now() - 30 * 24 * 60 * 60 * 1000);

    const [uptimeStats, recentIncidents] = await Promise.all([
      CheckResult.aggregate([
        {
          $match: {
            monitorId: { $in: monitorIds },
            checkedAt: { $gte: since30d },
          },
        },
        {
          $group: {
            _id: "$monitorId",
            totalChecks: { $sum: 1 },
            successfulChecks: {
              $sum: { $cond: [{ $eq: ["$status", "success"] }, 1, 0] },
            },
          },
        },
      ]),
      Incident.find({ monitorId: { $in: monitorIds } })
        .select("_id monitorId title description status severity startedAt resolvedAt")
        .sort({ startedAt: -1 })
        .limit(10)
        .lean(),
    ]);

    const uptimeMap = new Map(
      uptimeStats.map((s) => [
        s._id.toString(),
        s.totalChecks > 0
          ? Number(((s.successfulChecks / s.totalChecks) * 100).toFixed(2))
          : null,
      ]),
    );

    const services = monitors.map((m) => ({
      _id: m._id,
      name: m.name,
      type: m.type,
      status: m.status,
      lastCheckedAt: m.lastCheckedAt,
      lastResponseTime: m.lastResponseTime,
      uptime30d: uptimeMap.get(m._id.toString()) ?? null,
    }));

    const hasDown = services.some((s) => s.status === "down");
    const overallStatus =
      services.length === 0 ? "unknown" : hasDown ? "degraded" : "operational";

    return NextResponse.json({
      success: true,
      data: {
        statusPage: {
          title: project.statusPageTitle || project.name,
          description: project.statusPageDescription || project.description || "",
          slug: project.slug,
        },
        overallStatus,
        services,
        recentIncidents,
      },
    });
  } catch (error) {
    console.error("Public Status Page API Error:", error);
    return NextResponse.json(
      { success: false, message: "Failed to load status page" },
      { status: 500 },
    );
  }
}
```
```tsx
// NAYI FILE: src/app/status/[slug]/page.tsx
import type { Metadata } from "next";
import { notFound } from "next/navigation";
import connectDB from "@/lib/db";
import { CheckResult, Incident, Monitor, Project } from "@/models";

export const revalidate = 30; // 30 second ISR caching public status page ke liye

interface PageProps {
  params: Promise<{ slug: string }>;
}

export async function generateMetadata({ params }: PageProps): Promise<Metadata> {
  await connectDB();
  const { slug } = await params;
  const project = await Project.findOne({ slug: slug.toLowerCase(), isActive: true, isPublic: true })
    .select("name statusPageTitle statusPageDescription description")
    .lean();

  if (!project) return { title: "Status Page Not Found" };

  return {
    title: `${project.statusPageTitle || project.name} — Service Status`,
    description: project.statusPageDescription || project.description || "Live service uptime and incident updates.",
  };
}

function formatDuration(startedAt: Date, resolvedAt?: Date | null): string {
  const end = resolvedAt ? new Date(resolvedAt).getTime() : Date.now();
  const diffMin = Math.max(1, Math.round((end - new Date(startedAt).getTime()) / 60_000));
  if (diffMin < 60) return `${diffMin}m`;
  const hrs = Math.floor(diffMin / 60);
  const mins = diffMin % 60;
  return `${hrs}h ${mins}m`;
}

export default async function PublicStatusPage({ params }: PageProps) {
  await connectDB();
  const { slug } = await params;

  const project = await Project.findOne({
    slug: slug.toLowerCase().trim(),
    isActive: true,
    isPublic: true,
  })
    .select("name slug description statusPageTitle statusPageDescription")
    .lean();

  if (!project) notFound();

  const monitors = await Monitor.find({ projectId: project._id })
    .select("_id name type status lastCheckedAt lastResponseTime")
    .sort({ name: 1 })
    .lean();

  const monitorIds = monitors.map((m) => m._id);
  const since30d = new Date(Date.now() - 30 * 24 * 60 * 60 * 1000);

  const [uptimeStats, incidents] = await Promise.all([
    CheckResult.aggregate([
      { $match: { monitorId: { $in: monitorIds }, checkedAt: { $gte: since30d } } },
      {
        $group: {
          _id: "$monitorId",
          total: { $sum: 1 },
          success: { $sum: { $cond: [{ $eq: ["$status", "success"] }, 1, 0] } },
        },
      },
    ]),
    Incident.find({ monitorId: { $in: monitorIds } })
      .select("_id title description status severity startedAt resolvedAt")
      .sort({ startedAt: -1 })
      .limit(10)
      .lean(),
  ]);

  const uptimeMap = new Map(
    uptimeStats.map((u) => [
      u._id.toString(),
      u.total > 0 ? ((u.success / u.total) * 100).toFixed(2) : null,
    ]),
  );

  const anyDown = monitors.some((m) => m.status === "down");

  return (
    <main className="min-h-screen bg-slate-50 px-4 py-10">
      <div className="mx-auto max-w-4xl space-y-8">
        <header className="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm">
          <h1 className="text-2xl font-bold text-slate-900">
            {project.statusPageTitle || project.name}
          </h1>
          {(project.statusPageDescription || project.description) && (
            <p className="mt-2 text-sm text-slate-600">
              {project.statusPageDescription || project.description}
            </p>
          )}
          <div
            className={`mt-5 rounded-xl px-4 py-3 text-sm font-semibold ${
              anyDown
                ? "bg-red-50 text-red-700 border border-red-200"
                : "bg-emerald-50 text-emerald-700 border border-emerald-200"
            }`}
          >
            {anyDown
              ? "Some services are currently experiencing issues."
              : "All systems operational."}
          </div>
        </header>

        <section className="rounded-2xl border border-slate-200 bg-white shadow-sm">
          <div className="border-b border-slate-100 px-6 py-4">
            <h2 className="font-semibold text-slate-900">Monitored Services (Last 30 Days)</h2>
          </div>
          <div className="divide-y divide-slate-100">
            {monitors.length === 0 ? (
              <p className="p-6 text-sm text-slate-500">No services listed yet.</p>
            ) : (
              monitors.map((m) => {
                const uptime = uptimeMap.get(m._id.toString());
                return (
                  <div key={m._id.toString()} className="flex items-center justify-between px-6 py-4">
                    <div>
                      <p className="font-medium text-slate-900">{m.name}</p>
                      <p className="text-xs uppercase text-slate-400">{m.type}</p>
                    </div>
                    <div className="flex items-center gap-4">
                      <span className="text-sm font-medium text-slate-600">
                        {uptime !== null && uptime !== undefined ? `${uptime}% uptime` : "N/A"}
                      </span>
                      <span
                        className={`rounded-full px-3 py-1 text-xs font-semibold capitalize ${
                          m.status === "operational"
                            ? "bg-emerald-50 text-emerald-700"
                            : m.status === "down"
                              ? "bg-red-50 text-red-700"
                              : "bg-amber-50 text-amber-700"
                        }`}
                      >
                        {m.status}
                      </span>
                    </div>
                  </div>
                );
              })
            )}
          </div>
        </section>

        <section className="rounded-2xl border border-slate-200 bg-white shadow-sm">
          <div className="border-b border-slate-100 px-6 py-4">
            <h2 className="font-semibold text-slate-900">Recent Incidents</h2>
          </div>
          <div className="divide-y divide-slate-100">
            {incidents.length === 0 ? (
              <p className="p-6 text-sm text-slate-500">No recent incidents reported.</p>
            ) : (
              incidents.map((inc) => (
                <div key={inc._id.toString()} className="px-6 py-4">
                  <div className="flex items-center justify-between gap-3">
                    <h3 className="font-semibold text-slate-900">{inc.title}</h3>
                    <span className="rounded-full bg-slate-100 px-2.5 py-1 text-xs font-medium capitalize text-slate-700">
                      {inc.status} · {formatDuration(inc.startedAt, inc.resolvedAt)}
                    </span>
                  </div>
                  <p className="mt-1 text-sm text-slate-600">{inc.description}</p>
                  <p className="mt-2 text-xs text-slate-400">
                    Started: {new Date(inc.startedAt).toUTCString()}
                  </p>
                </div>
              ))
            )}
          </div>
        </section>
      </div>
    </main>
  );
}
```
```tsx
// src/app/(main)/history/page.tsx (isko replace/update karo)
"use client";

import { useCallback, useEffect, useState } from "react";
import { Activity, CheckCircle2, RefreshCw, XCircle } from "lucide-react";

interface MonitorOption {
  _id: string;
  name: string;
}

interface CheckRow {
  _id: string;
  monitorId: { _id: string; name: string } | string;
  status: "success" | "failure";
  statusCode: number | null;
  responseTime: number | null;
  errorMessage: string;
  checkedAt: string;
}

export default function GlobalHistoryPage() {
  const [monitors, setMonitors] = useState<MonitorOption[]>([]);
  const [checks, setChecks] = useState<CheckRow[]>([]);
  const [monitorId, setMonitorId] = useState("");
  const [status, setStatus] = useState("");
  const [from, setFrom] = useState("");
  const [to, setTo] = useState("");
  const [page, setPage] = useState(1);
  const [totalPages, setTotalPages] = useState(1);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    fetch("/api/monitors", { cache: "no-store" })
      .then((res) => res.json())
      .then((res) => {
        if (res.success && Array.isArray(res.data)) setMonitors(res.data);
      })
      .catch(() => {});
  }, []);

  const fetchHistory = useCallback(async () => {
    try {
      setLoading(true);
      setError("");
      const params = new URLSearchParams({ page: String(page), limit: "20" });
      if (monitorId) params.set("monitorId", monitorId);
      if (status) params.set("status", status);
      if (from) params.set("from", from);
      if (to) params.set("to", to);

      const res = await fetch(`/api/check-results?${params.toString()}`, {
        cache: "no-store",
      });
      const result = await res.json();
      if (!res.ok || !result.success) {
        throw new Error(result.message || "Failed to load history");
      }

      setChecks(result.data ?? []);
      setTotalPages(Math.max(1, result.pagination?.totalPages ?? 1));
    } catch (err) {
      setError(err instanceof Error ? err.message : "Failed to load history");
    } finally {
      setLoading(false);
    }
  }, [page, monitorId, status, from, to]);

  useEffect(() => {
    void fetchHistory();
  }, [fetchHistory]);

  return (
    <div className="mx-auto max-w-7xl space-y-6">
      <div className="flex flex-wrap items-center justify-between gap-4">
        <div>
          <h1 className="text-2xl font-bold text-slate-900">Check History</h1>
          <p className="mt-1 text-sm text-slate-500">
            Endpoint aur date range ke hisab se check history filter karein.
          </p>
        </div>
        <button
          type="button"
          onClick={() => void fetchHistory()}
          className="inline-flex items-center gap-2 rounded-lg border border-slate-200 bg-white px-4 py-2 text-sm font-semibold text-slate-700 hover:bg-slate-50"
        >
          <RefreshCw size={15} className={loading ? "animate-spin" : ""} />
          Refresh
        </button>
      </div>

      {/* Filters */}
      <div className="grid grid-cols-1 gap-3 rounded-xl border border-slate-200 bg-white p-4 sm:grid-cols-2 lg:grid-cols-4">
        <select
          value={monitorId}
          onChange={(e) => {
            setMonitorId(e.target.value);
            setPage(1);
          }}
          className="rounded-lg border border-slate-200 px-3 py-2 text-sm"
        >
          <option value="">All Monitors</option>
          {monitors.map((m) => (
            <option key={m._id} value={m._id}>
              {m.name}
            </option>
          ))}
        </select>

        <select
          value={status}
          onChange={(e) => {
            setStatus(e.target.value);
            setPage(1);
          }}
          className="rounded-lg border border-slate-200 px-3 py-2 text-sm"
        >
          <option value="">All Statuses</option>
          <option value="success">Success</option>
          <option value="failure">Failure</option>
        </select>

        <input
          type="date"
          value={from}
          onChange={(e) => {
            setFrom(e.target.value);
            setPage(1);
          }}
          className="rounded-lg border border-slate-200 px-3 py-2 text-sm"
        />

        <input
          type="date"
          value={to}
          onChange={(e) => {
            setTo(e.target.value);
            setPage(1);
          }}
          className="rounded-lg border border-slate-200 px-3 py-2 text-sm"
        />
      </div>

      {error && (
        <div className="rounded-lg border border-red-200 bg-red-50 p-4 text-sm text-red-700">
          {error}
        </div>
      )}

      <div className="overflow-hidden rounded-xl border border-slate-200 bg-white">
        {loading ? (
          <div className="flex min-h-56 items-center justify-center gap-2 text-slate-500">
            <Activity size={20} className="animate-pulse" /> Loading check history...
          </div>
        ) : checks.length === 0 ? (
          <div className="p-12 text-center text-sm text-slate-500">
            No check results matched your filters.
          </div>
        ) : (
          <div className="overflow-x-auto">
            <table className="w-full min-w-[750px] text-left text-sm">
              <thead className="bg-slate-50 text-xs uppercase text-slate-500">
                <tr>
                  <th className="px-5 py-3">Monitor</th>
                  <th className="px-5 py-3">Status</th>
                  <th className="px-5 py-3">HTTP</th>
                  <th className="px-5 py-3">Response Time</th>
                  <th className="px-5 py-3">Checked At</th>
                  <th className="px-5 py-3">Error</th>
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100">
                {checks.map((c) => (
                  <tr key={c._id}>
                    <td className="px-5 py-3 font-medium text-slate-800">
                      {typeof c.monitorId === "object" ? c.monitorId.name : "Monitor"}
                    </td>
                    <td className="px-5 py-3">
                      {c.status === "success" ? (
                        <span className="inline-flex items-center gap-1 rounded-full bg-emerald-50 px-2.5 py-0.5 text-xs font-semibold text-emerald-700">
                          <CheckCircle2 size={13} /> Success
                        </span>
                      ) : (
                        <span className="inline-flex items-center gap-1 rounded-full bg-red-50 px-2.5 py-0.5 text-xs font-semibold text-red-700">
                          <XCircle size={13} /> Failure
                        </span>
                      )}
                    </td>
                    <td className="px-5 py-3 text-slate-600">{c.statusCode ?? "—"}</td>
                    <td className="px-5 py-3 text-slate-600">
                      {c.responseTime !== null ? `${c.responseTime} ms` : "—"}
                    </td>
                    <td className="px-5 py-3 text-slate-500">
                      {new Date(c.checkedAt).toLocaleString("en-IN")}
                    </td>
                    <td className="max-w-xs truncate px-5 py-3 text-slate-500">
                      {c.errorMessage || "—"}
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        )}

        <div className="flex items-center justify-between border-t border-slate-100 px-5 py-3 text-sm">
          <span className="text-slate-500">
            Page {page} of {totalPages}
          </span>
          <div className="flex gap-2">
            <button
              type="button"
              disabled={page <= 1}
              onClick={() => setPage((p) => p - 1)}
              className="rounded-lg border border-slate-200 px-3 py-1.5 disabled:opacity-40"
            >
              Previous
            </button>
            <button
              type="button"
              disabled={page >= totalPages}
              onClick={() => setPage((p) => p + 1)}
              className="rounded-lg border border-slate-200 px-3 py-1.5 disabled:opacity-40"
            >
              Next
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}
```
```tsx
// src/app/(main)/settings/page.tsx (isko replace/update karo)
import Link from "next/link";
import { Settings, ShieldCheck, Clock3, Globe } from "lucide-react";

export default function SettingsPage() {
  return (
    <div className="mx-auto max-w-4xl space-y-6">
      <div className="flex items-center gap-3">
        <div className="rounded-xl bg-blue-50 p-3 text-blue-600">
          <Settings size={24} />
        </div>
        <div>
          <h1 className="text-2xl font-bold text-slate-900">Workspace Settings</h1>
          <p className="mt-1 text-sm text-slate-500">
            Monitoring defaults, security aur status page preferences.
          </p>
        </div>
      </div>

      <div className="grid grid-cols-1 gap-4 md:grid-cols-3">
        <div className="rounded-xl border border-slate-200 bg-white p-5">
          <Clock3 className="text-blue-600" size={20} />
          <h2 className="mt-3 font-semibold text-slate-900">Check Intervals</h2>
          <p className="mt-1 text-sm text-slate-500">
            Supported intervals: 5, 10, 15, 20, 25 aur 30 minutes.
          </p>
        </div>

        <div className="rounded-xl border border-slate-200 bg-white p-5">
          <ShieldCheck className="text-emerald-600" size={20} />
          <h2 className="mt-3 font-semibold text-slate-900">SSRF Protection</h2>
          <p className="mt-1 text-sm text-slate-500">
            Localhost, private IPs aur cloud metadata endpoints blocked hain.
          </p>
        </div>

        <div className="rounded-xl border border-slate-200 bg-white p-5">
          <Globe className="text-purple-600" size={20} />
          <h2 className="mt-3 font-semibold text-slate-900">Status Pages</h2>
          <p className="mt-1 text-sm text-slate-500">
            Project settings se public status page customize karein.
          </p>
          <Link
            href="/projects"
            className="mt-3 inline-block text-sm font-semibold text-blue-600 hover:underline"
          >
            Go to Projects →
          </Link>
        </div>
      </div>
    </div>
  );
}
```
- 💬 **Improvement me kya badla**: Public status page (`src/app/status/[slug]/page.tsx` + `src/app/api/status/[slug]/route.ts`) Server Component + ISR ke saath add kiya gaya hai bina kisi sensitive URL/token leak ke. Saath hi empty `/history` aur `/settings` files ko functional pages bana diya gaya hai.

---

## 4. 🟡 Important Improvements

### 1. Analytics Me Client-Side Waterfall Loop Khatam Karein (DB Aggregation + Date Filter)
- 📍 **Kahan**: `src/components/monitors/ResponseTimeChart.tsx` (lines 60–136), `src/components/monitors/UptimeAnalytics.tsx` (lines 59–131), `src/app/api/check-results/route.ts` (lines 6–161)
- ❓ **Problem kya hai**: `ResponseTimeChart` aur `UptimeAnalytics` dono `for (let page = 2; page <= totalPages; page++)` loop chalakar **poori check history** browser me fetch karte hain aur JS me filter/calculate karte hain. `/api/check-results` me date range (`from`/`to`) aur optional `monitorId` filter nahi hai.
- ⚠️ **Kyu problem hai**: 30 din me har 5 min par ~8,640 checks bante hain. Dono components milkar ek page visit par 170+ sequential API requests bhejenge, jisse UI freeze aur DB overload hogi.
- ⏱️ **Effort**: Medium
- ❌ **Purana Code**:
```ts
// src/components/monitors/ResponseTimeChart.tsx & UptimeAnalytics.tsx
for (let page = 2; page <= firstResult.pagination.totalPages; page++) {
  const response = await fetch(`/api/check-results?monitorId=${monitorId}&page=${page}&limit=100`);
  allChecks = [...allChecks, ...result.data];
}
```
- ✅ **Improved Code**:
```ts
// NAYI FILE: src/app/api/monitors/[id]/analytics/route.ts
import { NextResponse } from "next/server";
import mongoose from "mongoose";
import connectDB from "@/lib/db";
import { CheckResult, Incident, Monitor } from "@/models";

type RouteContext = { params: Promise<{ id: string }> };

const RANGE_HOURS: Record<string, number> = {
  "24h": 24,
  "7d": 24 * 7,
  "30d": 24 * 30,
};

export async function GET(request: Request, { params }: RouteContext) {
  try {
    await connectDB();
    const { id } = await params;

    if (!mongoose.Types.ObjectId.isValid(id)) {
      return NextResponse.json(
        { success: false, message: "Invalid monitor ID" },
        { status: 400 },
      );
    }

    const { searchParams } = new URL(request.url);
    const range = searchParams.get("range") || "24h";
    const hours = RANGE_HOURS[range] ?? 24;

    const now = new Date();
    const from = new Date(now.getTime() - hours * 60 * 60 * 1000);
    const monitorObjectId = new mongoose.Types.ObjectId(id);

    const monitorExists = await Monitor.exists({ _id: monitorObjectId });
    if (!monitorExists) {
      return NextResponse.json(
        { success: false, message: "Monitor not found" },
        { status: 404 },
      );
    }

    // 24h ke liye hourly buckets, 7d/30d ke liye 6h/daily buckets taaki chart smooth aur light rahe
    const bucketUnit = range === "24h" ? "hour" : range === "7d" ? "hour" : "day";
    const binSize = range === "7d" ? 6 : 1;

    const [summaryAgg, seriesAgg, incidents] = await Promise.all([
      CheckResult.aggregate([
        { $match: { monitorId: monitorObjectId, checkedAt: { $gte: from, $lte: now } } },
        {
          $group: {
            _id: null,
            totalChecks: { $sum: 1 },
            successfulChecks: {
              $sum: { $cond: [{ $eq: ["$status", "success"] }, 1, 0] },
            },
            avgResponseTime: {
              $avg: { $cond: [{ $eq: ["$status", "success"] }, "$responseTime", null] },
            },
            minResponseTime: {
              $min: { $cond: [{ $eq: ["$status", "success"] }, "$responseTime", null] },
            },
            maxResponseTime: {
              $max: { $cond: [{ $eq: ["$status", "success"] }, "$responseTime", null] },
            },
          },
        },
      ]),
      CheckResult.aggregate([
        {
          $match: {
            monitorId: monitorObjectId,
            status: "success",
            responseTime: { $ne: null },
            checkedAt: { $gte: from, $lte: now },
          },
        },
        {
          $group: {
            _id: {
              $dateTrunc: {
                date: "$checkedAt",
                unit: bucketUnit,
                binSize,
                timezone: "UTC",
              },
            },
            avgResponseTime: { $avg: "$responseTime" },
            minResponseTime: { $min: "$responseTime" },
            maxResponseTime: { $max: "$responseTime" },
            checks: { $sum: 1 },
          },
        },
        { $sort: { _id: 1 } },
      ]),
      Incident.find({
        monitorId: monitorObjectId,
        startedAt: { $lte: now },
        $or: [{ resolvedAt: null }, { resolvedAt: { $gte: from } }],
      })
        .select("startedAt resolvedAt")
        .lean(),
    ]);

    const summary = summaryAgg[0] ?? {
      totalChecks: 0,
      successfulChecks: 0,
      avgResponseTime: null,
      minResponseTime: null,
      maxResponseTime: null,
    };

    const total = summary.totalChecks;
    const successful = summary.successfulChecks;
    const failed = total - successful;
    const uptimePercentage = total > 0 ? Number(((successful / total) * 100).toFixed(2)) : null;

    // Selected range me longest recorded downtime calculate karna (ms me)
    let longestDowntimeMs = 0;
    for (const inc of incidents) {
      const startMs = Math.max(new Date(inc.startedAt).getTime(), from.getTime());
      const endMs = Math.min(
        inc.resolvedAt ? new Date(inc.resolvedAt).getTime() : now.getTime(),
        now.getTime(),
      );
      if (endMs > startMs) {
        longestDowntimeMs = Math.max(longestDowntimeMs, endMs - startMs);
      }
    }

    return NextResponse.json({
      success: true,
      data: {
        range,
        uptime: {
          total,
          successful,
          failed,
          uptimePercentage,
          downtimePercentage:
            uptimePercentage !== null ? Number((100 - uptimePercentage).toFixed(2)) : null,
          longestDowntimeMs,
        },
        responseTime: {
          average:
            summary.avgResponseTime !== null ? Math.round(summary.avgResponseTime) : null,
          minimum: summary.minResponseTime,
          maximum: summary.maxResponseTime,
          series: seriesAgg.map((point) => ({
            time: new Date(point._id).toISOString(),
            responseTime: Math.round(point.avgResponseTime),
            minResponseTime: point.minResponseTime,
            maxResponseTime: point.maxResponseTime,
            checks: point.checks,
          })),
        },
      },
    });
  } catch (error) {
    console.error("Monitor Analytics Error:", error);
    return NextResponse.json(
      { success: false, message: "Failed to load monitor analytics" },
      { status: 500 },
    );
  }
}
```
```ts
// src/app/api/check-results/route.ts (isko replace/update karo)
import { timingSafeEqual } from "node:crypto";
import { NextResponse } from "next/server";
import mongoose from "mongoose";
import connectDB from "@/lib/db";
import { CheckResult, Monitor } from "@/models";

export async function GET(request: Request) {
  try {
    await connectDB();
    const { searchParams } = new URL(request.url);

    const monitorId = searchParams.get("monitorId");
    const status = searchParams.get("status");
    const from = searchParams.get("from");
    const to = searchParams.get("to");
    const page = Number(searchParams.get("page") || 1);
    const limit = Number(searchParams.get("limit") || 10);

    if (monitorId && !mongoose.Types.ObjectId.isValid(monitorId)) {
      return NextResponse.json(
        { success: false, message: "Invalid monitorId" },
        { status: 400 },
      );
    }

    if (
      !Number.isInteger(page) ||
      !Number.isInteger(limit) ||
      page < 1 ||
      limit < 1 ||
      limit > 100
    ) {
      return NextResponse.json(
        { success: false, message: "Invalid page or limit" },
        { status: 400 },
      );
    }

    const filter: Record<string, unknown> = {};
    if (monitorId) filter.monitorId = new mongoose.Types.ObjectId(monitorId);
    if (status === "success" || status === "failure") filter.status = status;

    if (from || to) {
      const dateRange: Record<string, Date> = {};
      if (from) {
        const fromDate = new Date(from);
        if (Number.isNaN(fromDate.getTime())) {
          return NextResponse.json({ success: false, message: "Invalid from date" }, { status: 400 });
        }
        dateRange.$gte = fromDate;
      }
      if (to) {
        const toDate = new Date(to);
        if (Number.isNaN(toDate.getTime())) {
          return NextResponse.json({ success: false, message: "Invalid to date" }, { status: 400 });
        }
        // Agar YYYY-MM-DD format hai to din ka end include karo
        if (to.length === 10) toDate.setUTCHours(23, 59, 59, 999);
        dateRange.$lte = toDate;
      }
      filter.checkedAt = dateRange;
    }

    const skip = (page - 1) * limit;

    const [results, total] = await Promise.all([
      CheckResult.find(filter)
        .populate("monitorId", "name url type")
        .sort({ checkedAt: -1 })
        .skip(skip)
        .limit(limit)
        .lean(),
      CheckResult.countDocuments(filter),
    ]);

    return NextResponse.json(
      {
        success: true,
        pagination: { total, page, limit, totalPages: Math.ceil(total / limit) },
        data: results,
      },
      { status: 200 },
    );
  } catch (error) {
    console.error("GET Check Results Error:", error);
    return NextResponse.json(
      { success: false, message: "Failed to fetch check results" },
      { status: 500 },
    );
  }
}

export async function POST(request: Request) {
  try {
    await connectDB();

    const secret = request.headers.get("authorization")?.replace("Bearer ", "") ??
      request.headers.get("x-cron-secret") ?? "";
    const cronSecret = process.env.CRON_SECRET ?? "";

    const a = Buffer.from(secret);
    const b = Buffer.from(cronSecret);
    if (!cronSecret || a.length !== b.length || !timingSafeEqual(a, b)) {
      return NextResponse.json({ success: false, message: "Unauthorized" }, { status: 401 });
    }

    let body: Record<string, unknown>;
    try {
      body = (await request.json()) as Record<string, unknown>;
    } catch {
      return NextResponse.json({ success: false, message: "Invalid JSON" }, { status: 400 });
    }

    const { monitorId, status, statusCode, responseTime, errorMessage } = body;

    if (typeof monitorId !== "string" || !mongoose.Types.ObjectId.isValid(monitorId)) {
      return NextResponse.json({ success: false, message: "Invalid monitor ID" }, { status: 400 });
    }
    if (status !== "success" && status !== "failure") {
      return NextResponse.json({ success: false, message: "Invalid check status" }, { status: 400 });
    }

    const monitorExists = await Monitor.exists({ _id: monitorId });
    if (!monitorExists) {
      return NextResponse.json({ success: false, message: "Monitor not found" }, { status: 404 });
    }

    const checkResult = await CheckResult.create({
      monitorId,
      status,
      statusCode: typeof statusCode === "number" ? statusCode : null,
      responseTime: typeof responseTime === "number" ? responseTime : null,
      errorMessage: typeof errorMessage === "string" ? errorMessage.slice(0, 500) : "",
      checkedAt: new Date(),
    });

    return NextResponse.json(
      { success: true, message: "Check result created successfully", data: checkResult },
      { status: 201 },
    );
  } catch (error) {
    console.error("POST Check Result Error:", error);
    return NextResponse.json(
      { success: false, message: "Failed to create check result" },
      { status: 500 },
    );
  }
}
```
```tsx
// src/components/monitors/ResponseTimeChart.tsx (isko replace/update karo)
"use client";

import { useCallback, useEffect, useState } from "react";
import { Activity, AlertCircle, Clock, Loader2, RefreshCw, TrendingDown, TrendingUp } from "lucide-react";
import { CartesianGrid, Line, LineChart, ResponsiveContainer, Tooltip, XAxis, YAxis } from "recharts";

type TimeRange = "24h" | "7d" | "30d";

interface SeriesPoint {
  time: string;
  responseTime: number;
}

interface AnalyticsResponse {
  success: boolean;
  message?: string;
  data: {
    responseTime: {
      average: number | null;
      minimum: number | null;
      maximum: number | null;
      series: SeriesPoint[];
    };
  };
}

export default function ResponseTimeChart({ monitorId }: { monitorId: string }) {
  const [timeRange, setTimeRange] = useState<TimeRange>("24h");
  const [series, setSeries] = useState<SeriesPoint[]>([]);
  const [stats, setStats] = useState<{
    average: number | null;
    minimum: number | null;
    maximum: number | null;
  }>({ average: null, minimum: null, maximum: null });
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  // Ab sirf EK single server-aggregated API request jaati hai
  const fetchAnalytics = useCallback(
    async (signal?: AbortSignal) => {
      try {
        setLoading(true);
        setError("");

        const res = await fetch(
          `/api/monitors/${encodeURIComponent(monitorId)}/analytics?range=${timeRange}`,
          { cache: "no-store", signal },
        );
        const result: AnalyticsResponse = await res.json();

        if (!res.ok || !result.success) {
          throw new Error(result.message || "Failed to load response time analytics.");
        }

        setSeries(result.data.responseTime.series);
        setStats({
          average: result.data.responseTime.average,
          minimum: result.data.responseTime.minimum,
          maximum: result.data.responseTime.maximum,
        });
      } catch (err) {
        if (err instanceof Error && err.name === "AbortError") return;
        setError(err instanceof Error ? err.message : "Something went wrong.");
      } finally {
        if (!signal?.aborted) setLoading(false);
      }
    },
    [monitorId, timeRange],
  );

  useEffect(() => {
    const controller = new AbortController();
    void fetchAnalytics(controller.signal);
    return () => controller.abort();
  }, [fetchAnalytics]);

  const chartData = series.map((pt) => ({
    time: new Date(pt.time).toLocaleString("en-IN", {
      day: "2-digit",
      month: "short",
      hour: "2-digit",
      minute: "2-digit",
    }),
    responseTime: pt.responseTime,
  }));

  return (
    <section className="overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm">
      <div className="flex flex-col gap-4 border-b border-slate-100 p-5 sm:flex-row sm:items-center sm:justify-between">
        <div>
          <div className="flex items-center gap-2">
            <Activity size={20} className="text-blue-600" />
            <h2 className="text-lg font-bold text-slate-900">Response Time Analytics</h2>
          </div>
          <p className="mt-1 text-sm text-slate-500">
            Server-aggregated response latency trends.
          </p>
        </div>

        <button
          type="button"
          onClick={() => void fetchAnalytics()}
          disabled={loading}
          className="inline-flex items-center justify-center gap-2 rounded-lg border border-slate-200 px-4 py-2 text-sm font-semibold text-slate-600 hover:bg-slate-50 disabled:opacity-50"
        >
          <RefreshCw size={15} className={loading ? "animate-spin" : ""} />
          Refresh
        </button>
      </div>

      <div className="flex flex-wrap items-center gap-2 border-b border-slate-100 px-5 py-4">
        {([
          { label: "Last 24 Hours", value: "24h" },
          { label: "Last 7 Days", value: "7d" },
          { label: "Last 30 Days", value: "30d" },
        ] as const).map((option) => (
          <button
            key={option.value}
            type="button"
            onClick={() => setTimeRange(option.value)}
            className={`rounded-lg px-3 py-2 text-xs font-semibold transition ${
              timeRange === option.value
                ? "bg-blue-600 text-white"
                : "bg-slate-100 text-slate-600 hover:bg-slate-200"
            }`}
          >
            {option.label}
          </button>
        ))}
      </div>

      {error && (
        <div className="m-5 flex items-start gap-2 rounded-lg border border-red-200 bg-red-50 p-4 text-sm text-red-700">
          <AlertCircle size={18} className="mt-0.5 shrink-0" />
          <p>{error}</p>
        </div>
      )}

      {loading && (
        <div className="flex min-h-64 items-center justify-center gap-3 text-slate-500">
          <Loader2 size={22} className="animate-spin text-blue-600" />
          Loading analytics...
        </div>
      )}

      {!loading && !error && (
        <>
          <div className="grid grid-cols-1 gap-3 p-5 sm:grid-cols-3">
            <div className="rounded-xl border border-slate-100 bg-slate-50 p-4">
              <div className="flex items-center gap-2 text-slate-500">
                <Activity size={17} />
                <span className="text-sm">Average Response</span>
              </div>
              <p className="mt-3 text-2xl font-bold text-slate-900">
                {stats.average !== null ? `${stats.average} ms` : "—"}
              </p>
            </div>
            <div className="rounded-xl border border-slate-100 bg-slate-50 p-4">
              <div className="flex items-center gap-2 text-slate-500">
                <TrendingDown size={17} />
                <span className="text-sm">Fastest Response</span>
              </div>
              <p className="mt-3 text-2xl font-bold text-emerald-600">
                {stats.minimum !== null ? `${stats.minimum} ms` : "—"}
              </p>
            </div>
            <div className="rounded-xl border border-slate-100 bg-slate-50 p-4">
              <div className="flex items-center gap-2 text-slate-500">
                <TrendingUp size={17} />
                <span className="text-sm">Slowest Response</span>
              </div>
              <p className="mt-3 text-2xl font-bold text-slate-900">
                {stats.maximum !== null ? `${stats.maximum} ms` : "—"}
              </p>
            </div>
          </div>

          {chartData.length === 0 ? (
            <div className="flex min-h-64 flex-col items-center justify-center px-5 pb-6 text-center">
              <Clock size={32} className="mb-3 text-slate-300" />
              <h3 className="font-semibold text-slate-800">No response data available</h3>
              <p className="mt-1 text-sm text-slate-500">
                Successful checks for this time period will appear here.
              </p>
            </div>
          ) : (
            <div className="px-3 pb-6 sm:px-5">
              <div className="h-[300px] w-full">
                <ResponsiveContainer width="100%" height="100%">
                  <LineChart data={chartData} margin={{ top: 10, right: 15, left: 0, bottom: 10 }}>
                    <CartesianGrid strokeDasharray="3 3" vertical={false} />
                    <XAxis dataKey="time" tick={{ fontSize: 11 }} minTickGap={30} />
                    <YAxis tick={{ fontSize: 11 }} width={55} tickFormatter={(v) => `${v} ms`} />
                    <Tooltip formatter={(v) => [`${v} ms`, "Avg Response Time"]} />
                    <Line
                      type="monotone"
                      dataKey="responseTime"
                      stroke="#2563eb"
                      strokeWidth={2.5}
                      dot={chartData.length <= 24}
                      activeDot={{ r: 6 }}
                      connectNulls
                    />
                  </LineChart>
                </ResponsiveContainer>
              </div>
            </div>
          )}
        </>
      )}
    </section>
  );
}
```
```tsx
// src/components/monitors/UptimeAnalytics.tsx (isko replace/update karo)
"use client";

import { useCallback, useEffect, useState } from "react";
import { Activity, AlertCircle, CheckCircle2, Clock, Loader2, RefreshCw, XCircle } from "lucide-react";
import { Cell, Pie, PieChart, ResponsiveContainer, Tooltip } from "recharts";

type TimeRange = "24h" | "7d" | "30d";

interface UptimeData {
  total: number;
  successful: number;
  failed: number;
  uptimePercentage: number | null;
  downtimePercentage: number | null;
  longestDowntimeMs: number;
}

function formatDowntime(ms: number): string {
  if (ms <= 0) return "0m";
  const totalMin = Math.round(ms / 60_000);
  if (totalMin < 60) return `${totalMin}m`;
  const hours = Math.floor(totalMin / 60);
  const mins = totalMin % 60;
  return `${hours}h ${mins}m`;
}

export default function UptimeAnalytics({ monitorId }: { monitorId: string }) {
  const [timeRange, setTimeRange] = useState<TimeRange>("24h");
  const [uptime, setUptime] = useState<UptimeData>({
    total: 0,
    successful: 0,
    failed: 0,
    uptimePercentage: null,
    downtimePercentage: null,
    longestDowntimeMs: 0,
  });
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  const fetchUptime = useCallback(
    async (signal?: AbortSignal) => {
      try {
        setLoading(true);
        setError("");

        const res = await fetch(
          `/api/monitors/${encodeURIComponent(monitorId)}/analytics?range=${timeRange}`,
          { cache: "no-store", signal },
        );
        const result = await res.json();

        if (!res.ok || !result.success) {
          throw new Error(result.message || "Failed to load uptime analytics.");
        }

        setUptime(result.data.uptime);
      } catch (err) {
        if (err instanceof Error && err.name === "AbortError") return;
        setError(err instanceof Error ? err.message : "Something went wrong.");
      } finally {
        if (!signal?.aborted) setLoading(false);
      }
    },
    [monitorId, timeRange],
  );

  useEffect(() => {
    const controller = new AbortController();
    void fetchUptime(controller.signal);
    return () => controller.abort();
  }, [fetchUptime]);

  const uptimeVal = uptime.uptimePercentage ?? 0;
  const downtimeVal = uptime.downtimePercentage ?? 0;
  const chartData = [
    { name: "Uptime", value: uptime.successful, color: "#16a34a" },
    { name: "Downtime", value: uptime.failed, color: "#ef4444" },
  ];

  return (
    <section className="overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm">
      <div className="flex flex-col gap-4 border-b border-slate-100 p-5 sm:flex-row sm:items-center sm:justify-between">
        <div>
          <div className="flex items-center gap-2">
            <Activity size={20} className="text-blue-600" />
            <h2 className="text-lg font-bold text-slate-900">Uptime Analytics</h2>
          </div>
          <p className="mt-1 text-sm text-slate-500">
            Availability, failed checks aur longest recorded downtime.
          </p>
        </div>

        <button
          type="button"
          onClick={() => void fetchUptime()}
          disabled={loading}
          className="inline-flex items-center justify-center gap-2 rounded-lg border border-slate-200 px-4 py-2 text-sm font-semibold text-slate-600 hover:bg-slate-50 disabled:opacity-50"
        >
          <RefreshCw size={15} className={loading ? "animate-spin" : ""} />
          Refresh
        </button>
      </div>

      <div className="flex flex-wrap gap-2 border-b border-slate-100 px-5 py-4">
        {([
          { label: "Last 24 Hours", value: "24h" },
          { label: "Last 7 Days", value: "7d" },
          { label: "Last 30 Days", value: "30d" },
        ] as const).map((option) => (
          <button
            key={option.value}
            type="button"
            onClick={() => setTimeRange(option.value)}
            className={`rounded-lg px-3 py-2 text-xs font-semibold transition ${
              timeRange === option.value
                ? "bg-blue-600 text-white"
                : "bg-slate-100 text-slate-600 hover:bg-slate-200"
            }`}
          >
            {option.label}
          </button>
        ))}
      </div>

      {error && (
        <div className="m-5 flex items-start gap-2 rounded-lg border border-red-200 bg-red-50 p-4 text-sm text-red-700">
          <AlertCircle size={18} className="mt-0.5 shrink-0" />
          <p>{error}</p>
        </div>
      )}

      {loading && (
        <div className="flex min-h-64 items-center justify-center gap-3 text-slate-500">
          <Loader2 size={22} className="animate-spin text-blue-600" />
          Loading uptime analytics...
        </div>
      )}

      {!loading && !error && (
        <>
          <div className="grid grid-cols-1 gap-3 p-5 sm:grid-cols-2 lg:grid-cols-4">
            <div className="rounded-xl border border-slate-100 bg-slate-50 p-4">
              <div className="flex items-center gap-2 text-slate-500">
                <Activity size={17} />
                <span className="text-sm">Total Checks</span>
              </div>
              <p className="mt-3 text-2xl font-bold text-slate-900">{uptime.total}</p>
            </div>
            <div className="rounded-xl border border-slate-100 bg-slate-50 p-4">
              <div className="flex items-center gap-2 text-emerald-600">
                <CheckCircle2 size={17} />
                <span className="text-sm">Successful</span>
              </div>
              <p className="mt-3 text-2xl font-bold text-emerald-600">{uptime.successful}</p>
            </div>
            <div className="rounded-xl border border-slate-100 bg-slate-50 p-4">
              <div className="flex items-center gap-2 text-red-500">
                <XCircle size={17} />
                <span className="text-sm">Failed</span>
              </div>
              <p className="mt-3 text-2xl font-bold text-red-600">{uptime.failed}</p>
            </div>
            <div className="rounded-xl border border-slate-100 bg-slate-50 p-4">
              <div className="flex items-center gap-2 text-amber-600">
                <Clock size={17} />
                <span className="text-sm">Longest Downtime</span>
              </div>
              <p className="mt-3 text-2xl font-bold text-slate-900">
                {formatDowntime(uptime.longestDowntimeMs)}
              </p>
            </div>
          </div>

          {uptime.total === 0 ? (
            <div className="flex min-h-64 flex-col items-center justify-center px-5 pb-6 text-center">
              <Clock size={32} className="mb-3 text-slate-300" />
              <h3 className="font-semibold text-slate-800">No uptime data available</h3>
              <p className="mt-1 text-sm text-slate-500">
                Check records for this time period will appear here.
              </p>
            </div>
          ) : (
            <div className="grid grid-cols-1 items-center gap-6 px-5 pb-6 lg:grid-cols-2">
              <div className="relative h-[260px]">
                <ResponsiveContainer width="100%" height="100%">
                  <PieChart>
                    <Pie
                      data={chartData}
                      dataKey="value"
                      nameKey="name"
                      innerRadius={75}
                      outerRadius={105}
                      paddingAngle={uptime.failed > 0 ? 4 : 0}
                      stroke="none"
                    >
                      {chartData.map((entry) => (
                        <Cell key={entry.name} fill={entry.color} />
                      ))}
                    </Pie>
                    <Tooltip formatter={(value, name) => [`${value} checks`, name]} />
                  </PieChart>
                </ResponsiveContainer>
                <div className="pointer-events-none absolute inset-0 flex flex-col items-center justify-center">
                  <span className="text-3xl font-bold text-slate-900">
                    {uptimeVal.toFixed(2)}%
                  </span>
                  <span className="mt-1 text-xs font-medium text-slate-500">Uptime</span>
                </div>
              </div>

              <div className="space-y-5">
                <div>
                  <div className="mb-2 flex items-center justify-between text-sm">
                    <span className="font-medium text-slate-600">Uptime</span>
                    <span className="font-semibold text-emerald-600">{uptimeVal.toFixed(2)}%</span>
                  </div>
                  <div className="h-2 overflow-hidden rounded-full bg-slate-100">
                    <div className="h-full rounded-full bg-emerald-500" style={{ width: `${uptimeVal}%` }} />
                  </div>
                </div>
                <div>
                  <div className="mb-2 flex items-center justify-between text-sm">
                    <span className="font-medium text-slate-600">Downtime</span>
                    <span className="font-semibold text-red-600">{downtimeVal.toFixed(2)}%</span>
                  </div>
                  <div className="h-2 overflow-hidden rounded-full bg-slate-100">
                    <div className="h-full rounded-full bg-red-500" style={{ width: `${downtimeVal}%` }} />
                  </div>
                </div>
              </div>
            </div>
          )}
        </>
      )}
    </section>
  );
}
```
- 💬 **Improvement me kya badla**: Dono analytics components ab poori DB history download nahi karte, balki naye server-side MongoDB aggregation endpoint (`/api/monitors/[id]/analytics`) se downsampled series, uptime %, aur **longest recorded downtime** fetch karte hain. Saath hi `/api/check-results` me `from`/`to` date filter aur `status` filter add ho gaya hai.

---

### 2. `CheckResult` Data Retention (TTL) & Missing DB Indexes (`Monitor`, `CheckResult`)
- 📍 **Kahan**: `src/models/CheckResult.ts` (lines 56–59), `src/models/Monitor.ts` (lines 24–122)
- ❓ **Problem kya hai**:
  1. `CheckResult` par koi TTL index nahi hai aur `{ checkedAt: -1 }` global index missing hai (Dashboard API full collection scan karti hai).
  2. `Monitor` me `description`, `method`, `lockedUntil`, `downtimeStartedAt`, `responseTimeThresholdMs`, `maintenanceStartAt`/`EndAt` fields missing hain aur error message line 57 me `"5, 10, 15 or 30 minutes"` likha hai jabki `1200` (20) aur `1500` (25) bhi allowed hain.
- ⚠️ **Kyu problem hai**: Har 5 min par checks insert hone se MongoDB free tier jaldi bhar jayega aur Dashboard queries slow ho jayengi.
- ⏱️ **Effort**: Low
- ❌ **Purana Code**:
```ts
// src/models/CheckResult.ts
CheckResultSchema.index({ monitorId: 1, checkedAt: -1 });
// Global checkedAt index aur TTL retention missing!

// src/models/Monitor.ts
message: "Interval must be 5, 10, 15 or 30 minutes", // 20 aur 25 missing
```
- ✅ **Improved Code**:
```ts
// src/models/CheckResult.ts (isko replace/update karo)
import mongoose, { Schema, Model } from "mongoose";

export interface CheckResultLook {
  monitorId: mongoose.Types.ObjectId;
  status: "success" | "failure";
  statusCode?: number | null;
  responseTime?: number | null;
  isSlow?: boolean;
  errorMessage?: string;
  checkedAt: Date;
}

const CheckResultSchema = new Schema<CheckResultLook>(
  {
    monitorId: {
      type: Schema.Types.ObjectId,
      ref: "Monitor",
      required: [true, "Monitor ID is required"],
      index: true,
    },
    status: {
      type: String,
      enum: ["success", "failure"],
      required: [true, "Check status is required"],
    },
    statusCode: {
      type: Number,
      min: [100, "Invalid HTTP Status code"],
      max: [599, "Invalid HTTP Status code"],
      default: null,
    },
    responseTime: {
      type: Number,
      min: [0, "Response time cannot be negative"],
      default: null,
    },
    isSlow: {
      type: Boolean,
      default: false,
    },
    errorMessage: {
      type: String,
      trim: true,
      maxlength: [500, "Error message is too long"],
      default: "",
    },
    checkedAt: {
      type: Date,
      default: Date.now,
      required: true,
    },
  },
  {
    timestamps: true,
    versionKey: false,
  },
);

// Per-monitor history queries ke liye
CheckResultSchema.index({ monitorId: 1, checkedAt: -1 });
// Dashboard aur global history queries ke liye
CheckResultSchema.index({ checkedAt: -1 });
// 30 din se purane check results automatic delete hone ke liye (TTL index)
CheckResultSchema.index({ checkedAt: 1 }, { expireAfterSeconds: 60 * 60 * 24 * 30 });

const CheckResult: Model<CheckResultLook> =
  mongoose.models.CheckResult ||
  mongoose.model<CheckResultLook>("CheckResult", CheckResultSchema);

export default CheckResult;
```
```ts
// src/models/Monitor.ts (isko replace/update karo)
import mongoose, { Schema, Model, Types } from "mongoose";

export type MonitorType = "website" | "api";
export type MonitorStatus = "operational" | "down" | "paused";
export type MonitorHttpMethod = "GET" | "HEAD" | "POST";

export interface MonitorLook {
  projectId: Types.ObjectId;
  name: string;
  description?: string;
  url: string;
  type: MonitorType;
  method: MonitorHttpMethod;
  interval: number;
  timeout: number;
  expectedStatusCodes: number[];
  responseTimeThresholdMs?: number | null;
  status: MonitorStatus;
  enabled: boolean;
  failureCount: number;
  nextCheckAt: Date;
  lastCheckedAt: Date | null;
  lastResponseTime: number | null;
  lockedUntil?: Date | null;
  downtimeStartedAt?: Date | null;
  maintenanceStartAt?: Date | null;
  maintenanceEndAt?: Date | null;
  createdAt: Date;
  updatedAt: Date;
}

const MonitorSchema = new Schema<MonitorLook>(
  {
    projectId: {
      type: Schema.Types.ObjectId,
      ref: "Project",
      required: [true, "Project ID is required"],
      index: true,
    },
    name: {
      type: String,
      required: [true, "Monitor name is required"],
      trim: true,
      minlength: [2, "Monitor name must be at least 2 characters"],
      maxlength: [100, "Monitor name cannot exceed 100 characters"],
    },
    description: {
      type: String,
      trim: true,
      maxlength: [500, "Description cannot exceed 500 characters"],
      default: "",
    },
    url: {
      type: String,
      required: [true, "Monitor URL is required"],
      trim: true,
      maxlength: [2048, "URL is too long"],
    },
    type: {
      type: String,
      enum: {
        values: ["website", "api"],
        message: "Monitor type must be website or api",
      },
      required: true,
    },
    method: {
      type: String,
      enum: ["GET", "HEAD", "POST"],
      default: "GET",
    },
    interval: {
      type: Number,
      enum: {
        values: [300, 600, 900, 1200, 1500, 1800],
        message: "Interval must be 5, 10, 15, 20, 25 or 30 minutes",
      },
      default: 300,
    },
    timeout: {
      type: Number,
      min: [1000, "Timeout must be at least 1000 ms"],
      max: [30000, "Timeout cannot exceed 30000 ms"],
      default: 10000,
    },
    expectedStatusCodes: {
      type: [Number],
      default: [200],
      validate: {
        validator: (codes: number[]) =>
          codes.length > 0 &&
          codes.every((code) => Number.isInteger(code) && code >= 200 && code <= 599),
        message: "Provide valid expected HTTP status codes",
      },
    },
    responseTimeThresholdMs: {
      type: Number,
      min: 100,
      max: 30000,
      default: null,
    },
    status: {
      type: String,
      enum: ["operational", "down", "paused"],
      default: "operational",
      index: true,
    },
    enabled: {
      type: Boolean,
      default: true,
    },
    failureCount: {
      type: Number,
      min: [0, "Failure count cannot be negative"],
      validate: {
        validator: Number.isInteger,
        message: "Failure count must be an integer",
      },
      default: 0,
    },
    nextCheckAt: {
      type: Date,
      default: Date.now,
      index: true,
    },
    lastCheckedAt: {
      type: Date,
      default: null,
    },
    lastResponseTime: {
      type: Number,
      min: 0,
      default: null,
    },
    lockedUntil: {
      type: Date,
      default: null,
    },
    downtimeStartedAt: {
      type: Date,
      default: null,
    },
    maintenanceStartAt: {
      type: Date,
      default: null,
    },
    maintenanceEndAt: {
      type: Date,
      default: null,
    },
  },
  {
    timestamps: true,
    versionKey: false,
  },
);

MonitorSchema.index({ enabled: 1, nextCheckAt: 1, lockedUntil: 1 });

const Monitor: Model<MonitorLook> =
  mongoose.models.Monitor || mongoose.model<MonitorLook>("Monitor", MonitorSchema);

export default Monitor;
```
- 💬 **Improvement me kya badla**: `CheckResult` par `{ checkedAt: -1 }` aur 30-day TTL index add hua. `Monitor` me `description`, `method`, `lockedUntil`, `downtimeStartedAt`, `responseTimeThresholdMs`, aur maintenance window fields add hui aur validation messages ke typos fix kiye gaye.

---

### 3. Monitor `enabled` vs `"paused"` Sync + Shared Zod Validation (`zod` Unused Hai!)
- 📍 **Kahan**: `src/app/api/monitors/[id]/route.ts` (`PATCH` lines 53–323, `DELETE` lines 329–437) aur `package.json` (`zod` installed hai par unused hai)
- ❓ **Problem kya hai**:
  1. `PATCH /api/monitors/[id]` me `enabled: false` karne par `status: "paused"` set nahi hota.
  2. URL update karte waqt `validateMonitorTarget` call nahi hota.
  3. Manual `typeof` validation bahut lambi aur duplicate hai jabki `zod` already installed hai.
  4. `DELETE` me standalone MongoDB transaction crash risk hai.
- ⚠️ **Kyu problem hai**: Disabled monitor agar pehle `"down"` tha to hamesha `"down"` dikhta rahega, aur edit ke through SSRF URL inject ki ja sakti hai.
- ⏱️ **Effort**: Medium
- ❌ **Purana Code**:
```ts
// src/app/api/monitors/[id]/route.ts
if (data.enabled !== undefined) {
  monitor.enabled = data.enabled;
  if (data.enabled) monitor.nextCheckAt = new Date();
  // status ko "paused" ya "operational" par update hi nahi kiya!
}
```
- ✅ **Improved Code**:
```ts
// NAYI FILE: src/lib/validations/monitor.ts
import { z } from "zod";

export const ALLOWED_INTERVALS = [300, 600, 900, 1200, 1500, 1800] as const;

const monitorBaseFields = {
  name: z.string().trim().min(2, "Name kam se kam 2 chars ka ho").max(100),
  description: z.string().trim().max(500).optional().default(""),
  url: z
    .string()
    .trim()
    .max(2048, "URL 2048 characters se zyada nahi ho sakti")
    .refine((val) => {
      try {
        const u = new URL(val);
        return u.protocol === "http:" || u.protocol === "https:";
      } catch {
        return false;
      }
    }, "Sirf valid HTTP/HTTPS URL allow hai"),
  type: z.enum(["website", "api"]),
  method: z.enum(["GET", "HEAD", "POST"]).optional().default("GET"),
  interval: z
    .number()
    .int()
    .refine(
      (v) => (ALLOWED_INTERVALS as readonly number[]).includes(v),
      "Interval 5 se 30 minute ke beech hona chahiye",
    )
    .optional()
    .default(300),
  timeout: z.number().int().min(1000).max(30000).optional().default(10000),
  expectedStatusCodes: z
    .array(z.number().int().min(200).max(599))
    .min(1)
    .max(20)
    .optional()
    .default([200]),
  responseTimeThresholdMs: z.number().int().min(100).max(30000).nullable().optional().default(null),
};

export const createMonitorSchema = z.object({
  projectId: z.string().min(1, "Project ID required hai"),
  ...monitorBaseFields,
});

export const updateMonitorSchema = z
  .object({
    projectId: z.string().min(1).optional(),
    name: monitorBaseFields.name.optional(),
    description: z.string().trim().max(500).optional(),
    url: monitorBaseFields.url.optional(),
    type: monitorBaseFields.type.optional(),
    method: z.enum(["GET", "HEAD", "POST"]).optional(),
    interval: monitorBaseFields.interval.removeDefault().optional(),
    timeout: z.number().int().min(1000).max(30000).optional(),
    expectedStatusCodes: z.array(z.number().int().min(200).max(599)).min(1).max(20).optional(),
    responseTimeThresholdMs: z.number().int().min(100).max(30000).nullable().optional(),
    enabled: z.boolean().optional(),
  })
  .strict()
  .refine((data) => Object.keys(data).length > 0, "Kam se kam ek field update karein");
```
```ts
// src/app/api/monitors/[id]/route.ts (isko replace/update karo)
import { NextResponse } from "next/server";
import mongoose from "mongoose";
import connectDB from "@/lib/db";
import { CheckResult, Incident, IncidentHistory, Monitor, Project } from "@/models";
import { validateMonitorTarget } from "@/lib/monitoring/validateUrl";
import { updateMonitorSchema } from "@/lib/validations/monitor";
import { runWithOptionalTransaction } from "@/lib/with-optional-transaction";

type RouteContext = { params: Promise<{ id: string }> };

export async function GET(_request: Request, { params }: RouteContext) {
  try {
    await connectDB();
    const { id } = await params;

    if (!mongoose.Types.ObjectId.isValid(id)) {
      return NextResponse.json({ success: false, message: "Invalid monitor ID" }, { status: 400 });
    }

    const monitor = await Monitor.findById(id)
      .populate("projectId", "name slug isActive")
      .lean();

    if (!monitor) {
      return NextResponse.json({ success: false, message: "Monitor not found" }, { status: 404 });
    }

    return NextResponse.json({ success: true, data: monitor }, { status: 200 });
  } catch (error) {
    console.error("GET MONITOR ERROR:", error);
    return NextResponse.json({ success: false, message: "Failed to fetch monitor" }, { status: 500 });
  }
}

export async function PATCH(request: Request, { params }: RouteContext) {
  try {
    await connectDB();
    const { id } = await params;

    if (!mongoose.Types.ObjectId.isValid(id)) {
      return NextResponse.json({ success: false, message: "Invalid monitor ID" }, { status: 400 });
    }

    let rawBody: unknown;
    try {
      rawBody = await request.json();
    } catch {
      return NextResponse.json({ success: false, message: "Invalid JSON body" }, { status: 400 });
    }

    const parsed = updateMonitorSchema.safeParse(rawBody);
    if (!parsed.success) {
      return NextResponse.json(
        { success: false, message: parsed.error.issues[0]?.message ?? "Invalid input" },
        { status: 400 },
      );
    }

    const monitor = await Monitor.findById(id);
    if (!monitor) {
      return NextResponse.json({ success: false, message: "Monitor not found" }, { status: 404 });
    }

    const data = parsed.data;

    if (data.projectId !== undefined) {
      if (!mongoose.Types.ObjectId.isValid(data.projectId)) {
        return NextResponse.json({ success: false, message: "Invalid project ID" }, { status: 400 });
      }
      const targetProject = await Project.findById(data.projectId).select("isActive").lean();
      if (!targetProject || !targetProject.isActive) {
        return NextResponse.json(
          { success: false, message: "Target project not found or inactive" },
          { status: 400 },
        );
      }
      monitor.projectId = new mongoose.Types.ObjectId(data.projectId);
    }

    if (data.url !== undefined) {
      const ssrf = await validateMonitorTarget(data.url);
      if (!ssrf.valid || !ssrf.normalizedUrl) {
        return NextResponse.json({ success: false, message: ssrf.message }, { status: 400 });
      }
      monitor.url = ssrf.normalizedUrl;
    }

    if (data.name !== undefined) monitor.name = data.name;
    if (data.description !== undefined) monitor.description = data.description;
    if (data.type !== undefined) monitor.type = data.type;
    if (data.method !== undefined) monitor.method = data.method;
    if (data.interval !== undefined) monitor.interval = data.interval;
    if (data.timeout !== undefined) monitor.timeout = data.timeout;
    if (data.responseTimeThresholdMs !== undefined) {
      monitor.responseTimeThresholdMs = data.responseTimeThresholdMs;
    }
    if (data.expectedStatusCodes !== undefined) {
      monitor.expectedStatusCodes = [...new Set(data.expectedStatusCodes)];
    }

    // Enable/disable karte waqt status ko bhi "paused" / "operational" ke saath sync rakhna
    if (data.enabled !== undefined) {
      monitor.enabled = data.enabled;
      if (data.enabled) {
        monitor.status = "operational";
        monitor.failureCount = 0;
        monitor.nextCheckAt = new Date();
      } else {
        monitor.status = "paused";
        monitor.lockedUntil = null;
      }
    }

    await monitor.save();

    return NextResponse.json(
      { success: true, message: "Monitor updated successfully.", data: monitor },
      { status: 200 },
    );
  } catch (error) {
    console.error("UPDATE MONITOR ERROR:", error);
    return NextResponse.json({ success: false, message: "Failed to update monitor." }, { status: 500 });
  }
}

export async function DELETE(_request: Request, { params }: RouteContext) {
  try {
    await connectDB();
    const { id } = await params;

    if (!mongoose.Types.ObjectId.isValid(id)) {
      return NextResponse.json({ success: false, message: "Invalid monitor ID" }, { status: 400 });
    }

    const deletedCounts = { checkResults: 0, incidents: 0, incidentHistories: 0 };

    await runWithOptionalTransaction(async (session) => {
      const mQuery = Monitor.findById(id);
      const monitor = session ? await mQuery.session(session) : await mQuery;
      if (!monitor) throw new Error("MONITOR_NOT_FOUND");

      const incQuery = Incident.find({ monitorId: id }).select("_id").lean();
      const incidents = session ? await incQuery.session(session) : await incQuery;
      const incidentIds = incidents.map((inc) => inc._id);

      const historyRes = await IncidentHistory.deleteMany(
        { incidentId: { $in: incidentIds } },
        session ? { session } : undefined,
      );
      deletedCounts.incidentHistories = historyRes.deletedCount;

      const incRes = await Incident.deleteMany(
        { monitorId: id },
        session ? { session } : undefined,
      );
      deletedCounts.incidents = incRes.deletedCount;

      const chkRes = await CheckResult.deleteMany(
        { monitorId: id },
        session ? { session } : undefined,
      );
      deletedCounts.checkResults = chkRes.deletedCount;

      await Monitor.findByIdAndDelete(id, session ? { session } : undefined);
    });

    return NextResponse.json(
      {
        success: true,
        message: "Monitor and related records deleted successfully.",
        data: deletedCounts,
      },
      { status: 200 },
    );
  } catch (error) {
    if (error instanceof Error && error.message === "MONITOR_NOT_FOUND") {
      return NextResponse.json({ success: false, message: "Monitor not found" }, { status: 404 });
    }
    console.error("DELETE MONITOR ERROR:", error);
    return NextResponse.json({ success: false, message: "Failed to delete monitor." }, { status: 500 });
  }
}
```
- 💬 **Improvement me kya badla**: Duplicate manual `if/typeof` checks ko shared Zod schema (`createMonitorSchema` / `updateMonitorSchema`) se replace kiya gaya hai, `PATCH` me SSRF check + `"paused"` status sync + `projectId` change support add hua, aur `DELETE` ab standalone MongoDB par bhi crash nahi hoga.

---

### 4. Dashboard Query Optimization + Response-Time Trends Missing
- 📍 **Kahan**: `src/app/api/dashboard/route.ts` (lines 5–216), `src/types/dashboard.ts`, `src/app/(main)/dashboard/page.tsx`
- ❓ **Problem kya hai**:
  1. Dashboard API `Monitor.countDocuments()` ko 4 baar alag-alag call karta hai.
  2. Dashboard `uptimeTrend` me sirf check counts (`successfulChecks` / `failedChecks`) aate hain—**response-time trend** (`avgResponseTime`) calculate aur display hi nahi hota.
  3. Dashboard page par Refresh dabane par `loading` true nahi hota (spinner nahi ghumta) aur Recent Incidents / Checks rows clickable links nahi hain.
- ⚠️ **Kyu problem hai**: Problem statement me Dashboard par "Response-time trends" explicitly required hai, aur unnecessary queries latency badhati hain.
- ⏱️ **Effort**: Medium
- ❌ **Purana Code**:
```ts
// src/app/api/dashboard/route.ts
const [totalMonitors, operationalMonitors, downMonitors, pausedMonitors] = await Promise.all([
  Monitor.countDocuments(),
  Monitor.countDocuments({ status: "operational" }),
  Monitor.countDocuments({ status: "down" }),
  Monitor.countDocuments({ status: "paused" }),
]);
// uptimeTrend $group me avgResponseTime missing hai!
```
- ✅ **Improved Code**:
```ts
// src/types/dashboard.ts (isko replace/update karo)
export interface MonitorInfo {
  _id: string;
  name: string;
  url?: string;
  type?: "website" | "api";
  status?: string;
}

export interface IncidentInfo {
  _id: string;
  title: string;
  severity: "minor" | "major" | "critical";
  status: string;
  startedAt: string;
  monitorId?: MonitorInfo | null;
}

export interface CheckInfo {
  _id: string;
  status: "success" | "failure";
  statusCode?: number | null;
  responseTime?: number | null;
  checkedAt: string;
  monitorId?: MonitorInfo | null;
}

export interface UptimeTrendPoint {
  time: string;
  totalChecks: number;
  successfulChecks: number;
  failedChecks: number;
  avgResponseTime: number | null;
}

export interface DashboardData {
  summary: {
    totalMonitors: number;
    operationalMonitors: number;
    downMonitors: number;
    pausedMonitors: number;
    activeIncidents: number;
  };
  uptime: {
    percentage: number | null;
    totalChecks: number;
    successfulChecks: number;
    failedChecks: number;
    avgResponseTime: number | null;
    period: string;
  };
  uptimeTrend: UptimeTrendPoint[];
  recentIncidents: IncidentInfo[];
  recentChecks: CheckInfo[];
}

export interface ApiResponse {
  success: boolean;
  message?: string;
  data: DashboardData;
}
```
```ts
// src/app/api/dashboard/route.ts (isko replace/update karo)
import { NextResponse } from "next/server";
import connectDB from "@/lib/db";
import { Monitor, CheckResult, Incident } from "@/models";

export async function GET() {
  try {
    await connectDB();

    const now = new Date();
    const last24Hours = new Date(now.getTime() - 24 * 60 * 60 * 1000);

    const [monitorCounts, activeIncidents, recentIncidents, recentChecks, uptimeData, hourlyTrend] =
      await Promise.all([
        // 4 countDocuments ko 1 aggregation query me combine kiya gaya
        Monitor.aggregate([{ $group: { _id: "$status", count: { $sum: 1 } } }]),
        Incident.countDocuments({ status: { $ne: "resolved" } }),
        Incident.find()
          .populate("monitorId", "name url type status")
          .sort({ startedAt: -1 })
          .limit(5)
          .lean(),
        CheckResult.find()
          .populate("monitorId", "name url type status")
          .sort({ checkedAt: -1 })
          .limit(5)
          .lean(),
        CheckResult.aggregate([
          { $match: { checkedAt: { $gte: last24Hours, $lte: now } } },
          {
            $group: {
              _id: null,
              totalChecks: { $sum: 1 },
              successfulChecks: {
                $sum: { $cond: [{ $eq: ["$status", "success"] }, 1, 0] },
              },
              avgResponseTime: {
                $avg: { $cond: [{ $eq: ["$status", "success"] }, "$responseTime", null] },
              },
            },
          },
        ]),
        CheckResult.aggregate([
          { $match: { checkedAt: { $gte: last24Hours, $lte: now } } },
          {
            $group: {
              _id: {
                $dateTrunc: { date: "$checkedAt", unit: "hour", timezone: "UTC" },
              },
              totalChecks: { $sum: 1 },
              successfulChecks: {
                $sum: { $cond: [{ $eq: ["$status", "success"] }, 1, 0] },
              },
              failedChecks: {
                $sum: { $cond: [{ $eq: ["$status", "failure"] }, 1, 0] },
              },
              avgResponseTime: {
                $avg: { $cond: [{ $eq: ["$status", "success"] }, "$responseTime", null] },
              },
            },
          },
          { $sort: { _id: 1 } },
        ]),
      ]);

    const statusCountMap = new Map<string, number>(
      monitorCounts.map((item) => [String(item._id), Number(item.count)]),
    );

    const operationalMonitors = statusCountMap.get("operational") ?? 0;
    const downMonitors = statusCountMap.get("down") ?? 0;
    const pausedMonitors = statusCountMap.get("paused") ?? 0;
    const totalMonitors = operationalMonitors + downMonitors + pausedMonitors;

    const totalChecks = uptimeData[0]?.totalChecks ?? 0;
    const successfulChecks = uptimeData[0]?.successfulChecks ?? 0;
    const failedChecks = totalChecks - successfulChecks;
    const uptimePercentage =
      totalChecks > 0 ? Number(((successfulChecks / totalChecks) * 100).toFixed(2)) : null;
    const avgResponseTime =
      uptimeData[0]?.avgResponseTime != null ? Math.round(uptimeData[0].avgResponseTime) : null;

    const hourlyMap = new Map(
      hourlyTrend.map((item) => [new Date(item._id).getTime(), item]),
    );

    const currentHour = new Date(now);
    currentHour.setUTCMinutes(0, 0, 0);

    const hourlyHistory = Array.from({ length: 24 }, (_, index) => {
      const hour = new Date(currentHour);
      hour.setUTCHours(currentHour.getUTCHours() - (23 - index));
      const result = hourlyMap.get(hour.getTime());

      return {
        time: hour.toISOString(),
        totalChecks: result?.totalChecks ?? 0,
        successfulChecks: result?.successfulChecks ?? 0,
        failedChecks: result?.failedChecks ?? 0,
        avgResponseTime:
          result?.avgResponseTime != null ? Math.round(result.avgResponseTime) : null,
      };
    });

    return NextResponse.json(
      {
        success: true,
        data: {
          summary: {
            totalMonitors,
            operationalMonitors,
            downMonitors,
            pausedMonitors,
            activeIncidents,
          },
          uptime: {
            percentage: uptimePercentage,
            totalChecks,
            successfulChecks,
            failedChecks,
            avgResponseTime,
            period: "24 hours",
          },
          uptimeTrend: hourlyHistory,
          recentIncidents,
          recentChecks,
        },
      },
      { status: 200 },
    );
  } catch (error) {
    console.error("Dashboard API Error:", error);
    return NextResponse.json(
      { success: false, message: "Failed to fetch dashboard data" },
      { status: 500 },
    );
  }
}
```
- 💬 **Improvement me kya badla**: 4 `Monitor.countDocuments` queries ko ek `$group` aggregation me badal diya gaya, aur `uptimeTrend` me `avgResponseTime` shamil kiya gaya taaki Dashboard par Response-Time Trend chart bhi render ho sake.

---

### 5. Incident Management Gaps: Duration Display, Timeline Update `POST` API, aur Manual Incident UI
- 📍 **Kahan**: `src/app/api/incidents/[id]/history/route.ts` (sirf `GET` hai), `src/app/api/incidents/route.ts` (`POST` line 198), `src/app/(main)/incidents/[id]/page.tsx`
- ❓ **Problem kya hai**:
  1. `POST /api/incidents/[id]/history` endpoint aur UI form missing hai—users custom timeline updates/comments add nahi kar sakte.
  2. Incident duration (`startedAt` se `resolvedAt`/abhi tak) calculate karke dikhaya nahi gaya.
  3. `POST /api/incidents` me `request.json()` try/catch nahi hai aur `status` undefined hone par explicit `"investigating"` fallback nahi hai (`isManual: true` set hona chahiye).
- ⚠️ **Kyu problem hai**: Users incident par investigation notes ya duration track nahi kar paate.
- ⏱️ **Effort**: Medium
- ❌ **Purana Code**:
```ts
// src/app/api/incidents/[id]/history/route.ts
// Sirf GET export hai, POST update add karne ka koi route nahi hai!

// src/app/api/incidents/route.ts
status: status, // Agar body.status undefined ho to explicit default aur isManual: true nahi hai
```
- ✅ **Improved Code**:
```ts
// src/app/api/incidents/[id]/history/route.ts (isko replace/update karo)
import { NextResponse } from "next/server";
import mongoose from "mongoose";
import { z } from "zod";
import connectDB from "@/lib/db";
import { Incident, IncidentHistory } from "@/models";
import { runWithOptionalTransaction } from "@/lib/with-optional-transaction";

type RouteContext = { params: Promise<{ id: string }> };

const addIncidentUpdateSchema = z.object({
  message: z.string().trim().min(3, "Message kam se kam 3 chars ka ho").max(1000),
  status: z
    .enum(["investigating", "identified", "monitoring", "resolved"])
    .nullable()
    .optional(),
});

export async function GET(_request: Request, { params }: RouteContext) {
  try {
    await connectDB();
    const { id } = await params;

    if (!mongoose.Types.ObjectId.isValid(id)) {
      return NextResponse.json({ success: false, message: "Invalid incident ID" }, { status: 400 });
    }

    const exists = await Incident.exists({ _id: id });
    if (!exists) {
      return NextResponse.json({ success: false, message: "Incident not found" }, { status: 404 });
    }

    const updates = await IncidentHistory.find({ incidentId: id })
      .sort({ createdAt: 1 })
      .lean();

    return NextResponse.json({ success: true, count: updates.length, data: updates });
  } catch (error) {
    console.error("GET Incident History Error:", error);
    return NextResponse.json(
      { success: false, message: "Failed to fetch incident update history" },
      { status: 500 },
    );
  }
}

// Users ko incident timeline par custom updates/notes aur optional status change add karne dena
export async function POST(request: Request, { params }: RouteContext) {
  try {
    await connectDB();
    const { id } = await params;

    if (!mongoose.Types.ObjectId.isValid(id)) {
      return NextResponse.json({ success: false, message: "Invalid incident ID" }, { status: 400 });
    }

    let rawBody: unknown;
    try {
      rawBody = await request.json();
    } catch {
      return NextResponse.json({ success: false, message: "Invalid JSON body" }, { status: 400 });
    }

    const parsed = addIncidentUpdateSchema.safeParse(rawBody);
    if (!parsed.success) {
      return NextResponse.json(
        { success: false, message: parsed.error.issues[0]?.message ?? "Invalid update payload" },
        { status: 400 },
      );
    }

    const { message, status } = parsed.data;

    const createdEntry = await runWithOptionalTransaction(async (session) => {
      const q = Incident.findById(id);
      const incident = session ? await q.session(session) : await q;
      if (!incident) throw new Error("INCIDENT_NOT_FOUND");

      if (status && incident.status !== status) {
        incident.status = status;
        incident.resolvedAt = status === "resolved" ? new Date() : null;
        await incident.save(session ? { session } : undefined);
      }

      const [entry] = await IncidentHistory.create(
        [
          {
            incidentId: incident._id,
            message,
            status: status ?? null,
          },
        ],
        session ? { session } : undefined,
      );

      return entry;
    });

    return NextResponse.json(
      { success: true, message: "Incident update added", data: createdEntry },
      { status: 201 },
    );
  } catch (error) {
    if (error instanceof Error && error.message === "INCIDENT_NOT_FOUND") {
      return NextResponse.json({ success: false, message: "Incident not found" }, { status: 404 });
    }
    console.error("POST Incident History Error:", error);
    return NextResponse.json(
      { success: false, message: "Failed to add incident update" },
      { status: 500 },
    );
  }
}
```
```ts
// Incident Duration Helper (src/app/(main)/incidents/[id]/page.tsx me use karein)
export function formatIncidentDuration(startedAt: string, resolvedAt: string | null): string {
  const start = new Date(startedAt).getTime();
  const end = resolvedAt ? new Date(resolvedAt).getTime() : Date.now();
  if (!Number.isFinite(start) || !Number.isFinite(end) || end < start) return "0m";

  const totalSeconds = Math.floor((end - start) / 1000);
  const days = Math.floor(totalSeconds / 86400);
  const hours = Math.floor((totalSeconds % 86400) / 3600);
  const minutes = Math.floor((totalSeconds % 3600) / 60);
  const seconds = totalSeconds % 60;

  if (days > 0) return `${days}d ${hours}h ${minutes}m`;
  if (hours > 0) return `${hours}h ${minutes}m`;
  if (minutes > 0) return `${minutes}m ${seconds}s`;
  return `${seconds}s`;
}
```
- 💬 **Improvement me kya badla**: Ab users `POST /api/incidents/[id]/history` se timeline par custom messages aur status updates post kar sakte hain (standalone MongoDB safe transaction ke saath), aur `formatIncidentDuration` helper incident card par exact downtime duration dikha sakta hai. *(Saath hi `src/app/api/incidents/route.ts` ke `POST` me `isManual: true` aur `status: status ?? "investigating"` add karein.)*

---

### 6. Debug Routes Hardening & Project Validation Fixes (`Project.ts`, `api/projects/*`, `api/health/db`)
- 📍 **Kahan**: `src/app/api/health/db/route.ts` (line 9), `src/app/api/test-models/route.ts`, `src/models/Project.ts`, `src/app/api/projects/route.ts`, `src/app/api/projects/[id]/route.ts` (lines 86 & 141–190)
- ❓ **Problem kya hai**:
  1. `/api/health/db` error aane par raw `String(error)` client ko bhejta hai (DB connection URI/host leak risk). `/api/test-models` dev route production me open hai.
  2. `POST /api/projects` aur `PATCH /api/projects/[id]` me `slug` format regex validate nahi hota, `request.json()` try/catch missing hai, `DELETE /api/projects/[id]` me `connectDB()` missing hai, aur `ValidationError`/`11000` errors par 500 return hota hai.
  3. `Project.ts` me typo (`projectlook`, `charecteor`), `versionKey` off nahi hai, aur public status page customization fields (`statusPageTitle`, `statusPageDescription`, `isPublic`) missing hain.
- ⚠️ **Kyu problem hai**: Raw DB error leak hona security risk hai aur project validation gaps duplicate/broken slugs allow karte hain.
- ⏱️ **Effort**: Low
- ❌ **Purana Code**:
```ts
// src/app/api/health/db/route.ts
return Response.json({ ok: false, error: String(error) }, { status: 500 });

// src/app/api/projects/[id]/route.ts
export async function DELETE(request: Request, { params }: RouteContext) {
  try {
    const { id } = await params; // connectDB() missing!
```
- ✅ **Improved Code**:
```ts
// src/app/api/health/db/route.ts (isko replace/update karo)
import { NextResponse } from "next/server";
import connectDB from "@/lib/db";

export async function GET() {
  try {
    await connectDB();
    return NextResponse.json({ ok: true, message: "Database connected" });
  } catch (error) {
    // Error details sirf server logs me rakho, client par leak mat karo
    console.error("DB Health Check Error:", error);
    return NextResponse.json(
      { ok: false, message: "Database connection unavailable" },
      { status: 500 },
    );
  }
}
```
```ts
// src/models/Project.ts (isko replace/update karo)
import mongoose, { Model, Schema } from "mongoose";

export interface ProjectLook {
  name: string;
  description?: string;
  slug: string;
  isActive: boolean;
  isPublic: boolean;
  statusPageTitle?: string;
  statusPageDescription?: string;
  createdAt: Date;
  updatedAt: Date;
}

const ProjectSchema = new Schema<ProjectLook>(
  {
    name: {
      type: String,
      required: [true, "Project name is required"],
      trim: true,
      minlength: [2, "Project name must be at least 2 characters"],
      maxlength: [100, "Project name cannot exceed 100 characters"],
    },
    description: {
      type: String,
      trim: true,
      maxlength: [500, "Description cannot exceed 500 characters"],
      default: "",
    },
    slug: {
      type: String,
      required: [true, "Project slug is required"],
      trim: true,
      lowercase: true,
      unique: true,
      match: [/^[a-z0-9]+(?:-[a-z0-9]+)*$/, "Slug sirf lowercase letters, numbers aur hyphens allow karta hai"],
    },
    isActive: {
      type: Boolean,
      default: true,
    },
    isPublic: {
      type: Boolean,
      default: true,
    },
    statusPageTitle: {
      type: String,
      trim: true,
      maxlength: [120, "Status page title cannot exceed 120 characters"],
      default: "",
    },
    statusPageDescription: {
      type: String,
      trim: true,
      maxlength: [500, "Status page description cannot exceed 500 characters"],
      default: "",
    },
  },
  {
    timestamps: true,
    versionKey: false,
  },
);

const Project: Model<ProjectLook> =
  mongoose.models.Project || mongoose.model<ProjectLook>("Project", ProjectSchema);

export default Project;
```
```ts
// src/app/api/projects/route.ts (isko replace/update karo)
import { NextResponse } from "next/server";
import { z } from "zod";
import connectDB from "@/lib/db";
import { Project } from "@/models";

const createProjectSchema = z.object({
  name: z.string().trim().min(2, "Name kam se kam 2 chars ka ho").max(100),
  description: z.string().trim().max(500).optional().default(""),
  slug: z
    .string()
    .trim()
    .toLowerCase()
    .regex(/^[a-z0-9]+(?:-[a-z0-9]+)*$/, "Slug format galat hai (e.g. my-api-status)"),
  isPublic: z.boolean().optional().default(true),
  statusPageTitle: z.string().trim().max(120).optional().default(""),
  statusPageDescription: z.string().trim().max(500).optional().default(""),
});

export async function GET() {
  try {
    await connectDB();
    const projects = await Project.find().sort({ createdAt: -1 }).lean();
    return NextResponse.json({ success: true, count: projects.length, data: projects });
  } catch (error) {
    console.error("Get projects Error:", error);
    return NextResponse.json(
      { success: false, message: "Failed to load projects" },
      { status: 500 },
    );
  }
}

export async function POST(request: Request) {
  try {
    await connectDB();

    let rawBody: unknown;
    try {
      rawBody = await request.json();
    } catch {
      return NextResponse.json({ success: false, message: "Invalid JSON body" }, { status: 400 });
    }

    const parsed = createProjectSchema.safeParse(rawBody);
    if (!parsed.success) {
      return NextResponse.json(
        { success: false, message: parsed.error.issues[0]?.message ?? "Invalid project data" },
        { status: 400 },
      );
    }

    const existingProject = await Project.exists({ slug: parsed.data.slug });
    if (existingProject) {
      return NextResponse.json(
        { success: false, message: "Project with this slug already exists" },
        { status: 409 },
      );
    }

    const project = await Project.create(parsed.data);
    return NextResponse.json(
      { success: true, message: "Project created successfully", data: project },
      { status: 201 },
    );
  } catch (error) {
    const mongoErr = error as { code?: number };
    if (mongoErr.code === 11000) {
      return NextResponse.json(
        { success: false, message: "Project with this slug already exists" },
        { status: 409 },
      );
    }
    console.error("POST Project Error:", error);
    return NextResponse.json(
      { success: false, message: "Failed to create project" },
      { status: 500 },
    );
  }
}
```
```ts
// src/app/api/projects/[id]/route.ts (isko replace/update karo)
import { NextResponse } from "next/server";
import mongoose from "mongoose";
import { z } from "zod";
import connectDB from "@/lib/db";
import { Monitor, Project } from "@/models";

type RouteContext = { params: Promise<{ id: string }> };

const updateProjectSchema = z
  .object({
    name: z.string().trim().min(2).max(100).optional(),
    description: z.string().trim().max(500).optional(),
    slug: z
      .string()
      .trim()
      .toLowerCase()
      .regex(/^[a-z0-9]+(?:-[a-z0-9]+)*$/, "Invalid slug format")
      .optional(),
    isActive: z.boolean().optional(),
    isPublic: z.boolean().optional(),
    statusPageTitle: z.string().trim().max(120).optional(),
    statusPageDescription: z.string().trim().max(500).optional(),
  })
  .strict()
  .refine((d) => Object.keys(d).length > 0, "No valid fields provided");

export async function GET(_request: Request, { params }: RouteContext) {
  try {
    await connectDB();
    const { id } = await params;

    if (!mongoose.Types.ObjectId.isValid(id)) {
      return NextResponse.json({ success: false, message: "Invalid project ID" }, { status: 400 });
    }

    const project = await Project.findById(id).lean();
    if (!project) {
      return NextResponse.json({ success: false, message: "Project not found" }, { status: 404 });
    }

    const monitors = await Monitor.find({ projectId: id }).sort({ createdAt: -1 }).lean();
    const stats = {
      total: monitors.length,
      operational: monitors.filter((m) => m.status === "operational").length,
      down: monitors.filter((m) => m.status === "down").length,
      paused: monitors.filter((m) => m.status === "paused").length,
    };

    return NextResponse.json({
      success: true,
      message: "Project details fetched successfully",
      data: { project, monitors, stats },
    });
  } catch (error) {
    console.error("GET Project Details Error:", error);
    return NextResponse.json(
      { success: false, message: "Failed to fetch project details" },
      { status: 500 },
    );
  }
}

export async function DELETE(_request: Request, { params }: RouteContext) {
  try {
    await connectDB(); // Pehle yahan connectDB() missing tha!
    const { id } = await params;

    if (!mongoose.Types.ObjectId.isValid(id)) {
      return NextResponse.json({ success: false, message: "Invalid project ID" }, { status: 400 });
    }

    const project = await Project.findById(id);
    if (!project) {
      return NextResponse.json({ success: false, message: "Project not found" }, { status: 404 });
    }

    const monitorCount = await Monitor.countDocuments({ projectId: id });
    if (monitorCount > 0) {
      return NextResponse.json(
        {
          success: false,
          message: `This project has ${monitorCount} monitor(s). Remove or reassign them first.`,
          monitorCount,
        },
        { status: 409 },
      );
    }

    await Project.findByIdAndDelete(id);
    return NextResponse.json({ success: true, message: "Project deleted successfully" });
  } catch (error) {
    console.error("DELETE PROJECT ERROR:", error);
    return NextResponse.json(
      { success: false, message: "Failed to delete project" },
      { status: 500 },
    );
  }
}

export async function PATCH(request: Request, { params }: RouteContext) {
  try {
    await connectDB();
    const { id } = await params;

    if (!mongoose.Types.ObjectId.isValid(id)) {
      return NextResponse.json({ success: false, message: "Invalid project id" }, { status: 400 });
    }

    let rawBody: unknown;
    try {
      rawBody = await request.json();
    } catch {
      return NextResponse.json({ success: false, message: "Invalid JSON body" }, { status: 400 });
    }

    const parsed = updateProjectSchema.safeParse(rawBody);
    if (!parsed.success) {
      return NextResponse.json(
        { success: false, message: parsed.error.issues[0]?.message ?? "Invalid input" },
        { status: 400 },
      );
    }

    const updated = await Project.findByIdAndUpdate(
      id,
      { $set: parsed.data },
      { new: true, runValidators: true },
    );

    if (!updated) {
      return NextResponse.json({ success: false, message: "Project not found" }, { status: 404 });
    }

    return NextResponse.json({
      success: true,
      message: "Project updated successfully",
      data: updated,
    });
  } catch (error) {
    const mongoErr = error as { code?: number };
    if (mongoErr.code === 11000) {
      return NextResponse.json(
        { success: false, message: "Project with this slug already exists" },
        { status: 409 },
      );
    }
    console.error("PATCH Project Error:", error);
    return NextResponse.json(
      { success: false, message: "Failed to update project" },
      { status: 500 },
    );
  }
}
```
- 💬 **Improvement me kya badla**: `/api/health/db` se raw error leak hataya gaya, `Project` model me status page customization fields aur slug regex add kiya gaya, aur `DELETE /api/projects/[id]` me `connectDB()` add karke Zod validation + 409 duplicate handling lagayi gayi. *(Note: `src/models/index.ts` me `export type { projectlook }` ko `export type { ProjectLook }` update karna na bhulein.)*

---

## 5. 🟢 Nice-to-Have

### 1. Next.js App Router Best Practices (`loading.tsx`, `error.tsx`, `not-found.tsx`, `next.config.ts`)
- 📍 **Kahan**: `next.config.ts`, `src/app/(main)/`, `src/app/globals.css`
- ❓ **Problem kya hai**: Route-level `loading.tsx`, `error.tsx`, aur `not-found.tsx` missing hain. Har page `"use client"` hai aur `useEffect` se fetch karta hai. `next.config.ts` me unused experimental flags (`cacheComponents`, `partialPrefetching`, `agentFeedback`) set hain.
- ⚠️ **Kyu problem hai**: Uncaught errors par user ko blank/default Next error page dikhta hai aur client-side fetch waterfalls se initial paint slow hota hai.
- ⏱️ **Effort**: Low
- ❌ **Purana Code**:
```ts
// next.config.ts
const nextConfig: NextConfig = {
  experimental: { agentFeedback: true },
  cacheComponents: true,
  partialPrefetching: true,
  // ...
};
```
- ✅ **Improved Code**:
```ts
// next.config.ts (isko replace/update karo)
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async redirects() {
    return [
      {
        source: "/",
        destination: "/dashboard",
        permanent: false,
      },
    ];
  },
};

export default nextConfig;
```
```tsx
// NAYI FILE: src/app/(main)/error.tsx
"use client";

export default function MainSectionError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div className="mx-auto max-w-xl rounded-2xl border border-red-200 bg-white p-8 text-center shadow-sm">
      <h2 className="text-lg font-bold text-slate-900">Kuchh gadbad ho gayi</h2>
      <p className="mt-2 text-sm text-slate-500">
        {error.message || "Page load karte waqt unexpected error aaya."}
      </p>
      <button
        type="button"
        onClick={reset}
        className="mt-5 rounded-lg bg-blue-600 px-4 py-2 text-sm font-semibold text-white hover:bg-blue-700"
      >
        Try Again
      </button>
    </div>
  );
}
```
```tsx
// NAYI FILE: src/app/(main)/loading.tsx
export default function MainSectionLoading() {
  return (
    <div className="mx-auto max-w-7xl space-y-6 animate-pulse">
      <div className="h-8 w-56 rounded-lg bg-slate-200" />
      <div className="grid grid-cols-1 gap-4 sm:grid-cols-2 xl:grid-cols-4">
        {[1, 2, 3, 4].map((i) => (
          <div key={i} className="h-32 rounded-2xl bg-slate-200" />
        ))}
      </div>
      <div className="h-72 rounded-2xl bg-slate-200" />
    </div>
  );
}
```
```tsx
// NAYI FILE: src/app/not-found.tsx
import Link from "next/link";

export default function NotFound() {
  return (
    <div className="flex min-h-screen flex-col items-center justify-center bg-slate-50 p-6 text-center">
      <h1 className="text-4xl font-bold text-slate-900">404</h1>
      <p className="mt-2 text-sm text-slate-600">Yeh page ya resource exist nahi karta.</p>
      <Link
        href="/dashboard"
        className="mt-5 rounded-lg bg-blue-600 px-4 py-2 text-sm font-semibold text-white hover:bg-blue-700"
      >
        Dashboard par wapas jayein
      </Link>
    </div>
  );
}
```
- 💬 **Improvement me kya badla**: Route-level loading skeleton, error boundary aur 404 page add kiye gaye hain aur `next.config.ts` se experimental unused flags hataye gaye hain.

---

### 2. UI/UX Polish: Sidebar Live Incidents Badge, Functional Navbar & Quick "Check Now"
- 📍 **Kahan**: `src/components/layout/Sidebar.tsx` (lines 68–112), `src/components/layout/Navbar.tsx` (lines 15–30 & 66–103), `src/app/(main)/monitors/[id]/page.tsx`, `src/app/(main)/monitors/new/page.tsx` (line 108)
- ❓ **Problem kya hai**:
  1. `Sidebar.tsx` me Incidents badge hamesha hardcoded `0` dikhata hai aur collapse button dead hai.
  2. `Navbar.tsx` me `/projects/*` aur `/incidents/*` ke liye title fallback `"Overview"` dikhta hai, aur Bell/Profile buttons kuchh nahi karte.
  3. `monitors/[id]/page.tsx` par `POST /api/monitors/[id]/check` ko trigger karne ke liye **"Check Now"** button nahi hai.
  4. `monitors/new/page.tsx` line 108 me `.filter(Boolean)` missing hone se `"200, "` fail hota hai.
- ⚠️ **Kyu problem hai**: Hardcoded `0` aur dead buttons user ko incomplete app ka feel dete hain aur manual check UI se missing rehta hai.
- ⏱️ **Effort**: Low
- ❌ **Purana Code**:
```tsx
// src/components/layout/Sidebar.tsx
{item.name === "Incidents" && (
  <span className="ml-auto rounded-full bg-red-100 px-2 py-0.5 text-[11px] font-semibold text-red-600">
    0
  </span>
)}
```
- ✅ **Improved Code**:
```tsx
// src/components/layout/Navbar.tsx (isko replace/update karo)
"use client";

import Link from "next/link";
import { usePathname } from "next/navigation";
import { Menu, ShieldCheck } from "lucide-react";

interface NavbarProps {
  onMenuClick: () => void;
}

function getPageTitle(pathname: string): string {
  if (pathname === "/dashboard") return "Dashboard";
  if (pathname.startsWith("/projects")) return "Projects";
  if (pathname.startsWith("/monitors")) return "Monitors";
  if (pathname.startsWith("/incidents")) return "Incidents";
  if (pathname.startsWith("/history")) return "Check History";
  if (pathname.startsWith("/settings")) return "Settings";
  return "Overview";
}

export default function Navbar({ onMenuClick }: NavbarProps) {
  const pathname = usePathname();
  const pageTitle = getPageTitle(pathname);

  return (
    <header className="sticky top-0 z-30 flex h-[70px] w-full items-center justify-between gap-3 border-b border-slate-200 bg-white px-4 sm:px-6 lg:px-8">
      <div className="flex min-w-0 items-center gap-3">
        <button
          type="button"
          aria-label="Open navigation menu"
          onClick={onMenuClick}
          className="shrink-0 rounded-lg p-2 text-slate-500 transition hover:bg-slate-100 lg:hidden"
        >
          <Menu size={21} />
        </button>

        <div className="min-w-0">
          <h1 className="truncate text-lg font-semibold text-slate-900">{pageTitle}</h1>
          <p className="hidden text-xs text-slate-500 sm:block">
            ArgusSiteSentinel Monitoring Platform
          </p>
        </div>
      </div>

      <div className="flex shrink-0 items-center gap-3">
        <Link
          href="/monitors/new"
          className="inline-flex items-center gap-1.5 rounded-lg bg-blue-600 px-3 py-2 text-xs font-semibold text-white hover:bg-blue-700"
        >
          <ShieldCheck size={15} />
          Add Monitor
        </Link>
      </div>
    </header>
  );
}
```
```tsx
// src/app/(main)/monitors/[id]/page.tsx me "Run Check Now" handler add karein:
async function handleRunCheckNow(monitorId: string, onSuccess: () => Promise<void>) {
  const res = await fetch(`/api/monitors/${monitorId}/check`, { method: "POST" });
  const result = await res.json();
  if (!res.ok || !result.success) {
    throw new Error(result.message || "Manual check failed");
  }
  await onSuccess();
}
```
- 💬 **Improvement me kya badla**: Navbar ke dead Bell/Admin buttons hatakar quick "Add Monitor" CTA aur sabhi routes ke liye accurate titles lagaye gaye, aur Monitor details ke liye instant "Check Now" handler diya gaya hai. *(Sidebar me `/api/dashboard` se `activeIncidents` fetch karke dynamic badge dikhayein.)*

---

### 3. Optional Features Blueprint: Email/Webhook Alerts & `.env.example` Cleanup
- 📍 **Kahan**: `.env.example`, `src/lib/monitoring/run-monitor-check.ts`, `src/app/api/test-models/route.ts`, `1.json`
- ❓ **Problem kya hai**: Optional features (Email/Webhook notifications, latency warning alerts) aur `.env.example` me `AUTH_SECRET` documentation missing hain; root me unused `1.json`, empty `src/components/projects/*.tsx`, aur `/api/test-models` dev route pade hain.
- ⚠️ **Kyu problem hai**: Production deploy par developer ko env variables aur alert hooks ka clear structure chahiye hota hai, aur dead files codebase ko cluttered banati hain.
- ⏱️ **Effort**: Medium
- ❌ **Purana Code**:
```env
# .env.example
MONGODB_URI=
CRON_SECRET=
NEXT_PUBLIC_APP_URL=http://localhost:3000
```
- ✅ **Improved Code**:
```env
# .env.example (isko replace/update karo)
MONGODB_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/argus
CRON_SECRET=replace-with-32-char-random-secret
AUTH_SECRET=replace-with-32-char-random-secret
NEXT_PUBLIC_APP_URL=http://localhost:3000
ALERT_WEBHOOK_URL=
```
```ts
// NAYI FILE: src/lib/monitoring/notifications.ts
interface AlertPayload {
  monitorName: string;
  monitorUrl: string;
  event: "down" | "recovered" | "slow_response";
  details: string;
}

// Down, recovery ya latency threshold breach par webhook/email notification bhejna
export async function sendMonitorAlert(payload: AlertPayload): Promise<void> {
  const webhookUrl = process.env.ALERT_WEBHOOK_URL;
  if (!webhookUrl) return;

  try {
    await fetch(webhookUrl, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        text: `[ArgusSiteSentinel] ${payload.event.toUpperCase()}: ${payload.monitorName} (${payload.monitorUrl}) - ${payload.details}`,
        timestamp: new Date().toISOString(),
      }),
      signal: AbortSignal.timeout(5000),
    });
  } catch (error) {
    // Notification failure ki wajah se main health-check crash nahi hona chahiye
    console.error("Alert delivery failed:", error);
  }
}
```
- 💬 **Improvement me kya badla**: `.env.example` complete kiya gaya hai aur ek non-blocking `sendMonitorAlert` helper diya gaya hai jise `incident_created` / `incident_resolved` / `isSlow` par call kiya ja sakta hai. Unused empty files (`src/components/projects/*.tsx`, `1.json`, `src/app/api/test-models/route.ts`) ko repo se delete kar dena chahiye.

---

## 6. 🎯 Top 5 Priority Actions

1. **Cron Lock & Concurrency Fix Karein**: `cron-lock.ts` me `ownerToker` typo fix karein, `Monitor` me `lockedUntil` atomic lock lagayein, cron loop ko batch concurrency (`Promise.allSettled`) me badlein, aur `vercel.json` + `GET` cron handler add karein.
2. **SSRF & DNS Rebinding Complete Karein**: `validateMonitorTarget()` ko `POST /api/monitors` aur `PATCH /api/monitors/[id]` me call karein, aur `health-check.ts` me pinned-IP HTTP/HTTPS request + 1MB response limit lagayein.
3. **Incident Integrity & DB Cold-Start Fixes**: `Incident.ts` par partial unique index lagayein, `runWithOptionalTransaction` use karein, `POST /api/monitors` + `DELETE /api/projects/[id]` me `connectDB()` add karein, aur `CheckResult` par `{ checkedAt: -1 }` + TTL index lagayein.
4. **Public Status Page (`/status/[slug]`) & Empty Pages Banayein**: Public status route (bina sensitive URL/error leak ke) implement karein aur empty `history/page.tsx` + `settings/page.tsx` files bharein.
5. **Analytics Waterfall Hatayein & Auth Lagayein**: `ResponseTimeChart` / `UptimeAnalytics` ke pagination loops ko `/api/monitors/[id]/analytics` DB aggregation se replace karein aur `middleware.ts` + session auth add karein.

---

## 7. 👍 Jo Achha Hai

* **Clean MongoDB Models & Indexing Basics**: `CheckResultSchema` par `{ monitorId: 1, checkedAt: -1 }` aur `MonitorSchema` par `{ enabled: 1, nextCheckAt: 1 }` compound indexes thoughtful hain.
* **Connection Caching (`src/lib/db.ts`)**: Hot reload aur serverless reuse ke liye cached promise pattern sahi tarike se likha gaya hai.
* **SSRF Foundation (`validateUrl.ts` + `redirect: "manual"`)**: `ipaddr.js` ke saath `parsed.range() !== "unicast"` check aur `health-check.ts` me `redirect: "manual"` + `AbortController` timeout lagana ek strong security mindset dikhata hai.
* **Flapping Prevention**: 3 consecutive failures (`failureCount >= 3`) ke baad hi monitor ko `"down"` mark karne aur incident create karne ka logic real-world monitoring best practice hai.
* **Incident History Audit Trail**: `IncidentHistory` collection alag se rakh kar har status/title/severity change record karna ek clean architectural decision hai.

---

## 8. 📈 Overall Rating: **5.5 / 10**

| Area | Score | Reason |
| :--- | :---: | :--- |
| **Security** | 4 / 10 | `ipaddr.js` + `redirect: "manual"` achha hai, par Auth/IDOR missing hai, save-time SSRF + DNS rebinding gap hai, aur `/api/health/db` error leak karta hai. |
| **Next.js Architecture** | 5.5 / 10 | App Router structure aur API route separation clean hai, lekin har page `"use client"` hai, `loading.tsx`/`error.tsx` missing hain, aur 2 linked pages empty hain. |
| **Code Quality** | 6 / 10 | TypeScript strictness aur helper separation achhi hai, par duplicate validation (`zod` unused), `ownerToker` typo bug, aur empty placeholder files quality kam karti hain. |
| **UI / UX** | 6 / 10 | Tailwind UI, skeletons, modals aur Recharts graphs clean aur responsive hain, par dead navbar/sidebar controls aur missing "Check Now" / incident duration UX adhura chhodte hain. |
| **Completeness** | 5.5 / 10 | Core CRUD, checks aur auto-incidents kaam karte hain, par Public Status Pages, longest downtime, dashboard latency trends, aur `/history` + `/settings` missing hain. |

---

## 9. 🗣️ Viva / Interview Tips

1. **Sawal: Tumne SSRF prevent karne ke liye kya kiya hai, aur DNS Rebinding kaise rukta hai?**
   * **Jawab**: Sirf string regex ya `localhost` check kaafi nahi hota kyunki attacker `127.0.0.1` ke decimal/hex forms ya public domain ko private IP par point kara sakta hai. Isliye pehle URL parse karke sirf `http:`/`https:` allow kiye, `dns.lookup({ all: true })` se saari resolved IPv4/IPv6 addresses ko `ipaddr.js` se `unicast` verify kiya, aur DNS rebinding (TOCTOU) rokne ke liye `fetch` ke bajaye direct pinned IP par `Host` header + TLS `servername` ke saath request bhejni chahiye aur redirects ko bhi re-validate karna chahiye.
2. **Sawal: Vercel serverless par background `setInterval` worker kyu nahi chalaya aur overlapping checks kaise prevent kiye?**
   * **Jawab**: Vercel functions stateless aur ephemeral hoti hain (idle hone par freeze/kill ho jati hain), isliye continuous worker nahi chalta. Monitoring external/Vercel Cron (`/api/cron/monitor-check`) se chalti hai jo `CRON_SECRET` (`timingSafeEqual`) se protected hai. Overlapping checks rokne ke liye global `CronLock` (heartbeat + `ownerToken`) aur per-monitor atomic `lockedUntil` (`findOneAndUpdate`) use kiya jata hai.
3. **Sawal: Ek single failed check par incident kyu nahi banaya (3 consecutive failures kyu)?**
   * **Jawab**: Network glitches ya transient timeouts ki wajah se false-positive alerts ("flapping") aate hain. 3 consecutive failures threshold rakhne se sirf genuine downtime par incident open hota hai, aur pehle failure ka `downtimeStartedAt` store karne se accurate downtime duration bhi record hoti hai.
4. **Sawal: Agar 50,000 check results DB me hon to chart/analytics slow kyu ho sakte hain aur tumne kaise solve kiya?**
   * **Jawab**: Client me saare paginated check results loop karke fetch karna N+1 waterfall aur memory bottleneck banata hai. Iske bajaye MongoDB Aggregation (`$match` + `$dateTrunc` + `$group`) se server par time-bucketed data aur uptime % calculate karke sirf chart points bhejne chahiye, aur `CheckResult` par `{ monitorId: 1, checkedAt: -1 }` compound index + 30-day TTL index lagana chahiye.
5. **Sawal: MongoDB transactions local standalone DB par fail kyu ho sakti hain aur Public Status Page par data leak se kaise bachte hain?**
   * **Jawab**: Multi-document transactions sirf MongoDB Replica Set (jaise Atlas) par chalti hain, standalone `mongod` par nahi—isliye ya to Atlas use karein ya fallback wrapper lagayein. Public status page (`/status/[slug]`) par sirf `name`, `status`, `uptime %`, aur incident summary expose karni chahiye; raw endpoint URL (jisme query API keys ho sakti hain) ya internal stack traces kabhi public projection me select nahi karne chahiye.
