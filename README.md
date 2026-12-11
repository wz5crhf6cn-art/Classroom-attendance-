<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ระบบเช็กชื่อและติดตามงานในห้องเรียน (18 คน)</title>
  <style>
    :root {
      --primary: #2563eb;
      --primary-dark: #1d4ed8;
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --present: #16a34a;
      --late: #d97706;
      --leave: #0284c7;
      --absent: #dc2626;
    }

    * {
      box-sizing: border-box;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      padding-bottom: 40px;
    }

    header {
      background: var(--primary);
      color: white;
      padding: 18px 16px;
      text-align: center;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
    }

    header h1 {
      margin: 0;
      font-size: 1.25rem;
    }

    header p {
      margin: 4px 0 0;
      font-size: 0.85rem;
      opacity: 0.9;
    }

    .container {
      max-width: 720px;
      margin: 0 auto;
      padding: 16px;
    }

    .tabs {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 16px;
    }

    .tab-btn {
      padding: 10px 8px;
      border: 1px solid var(--border);
      background: var(--card);
      color: var(--text);
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.9rem;
      cursor: pointer;
    }

    .tab-btn.active {
      background: var(--primary);
      color: white;
      border-color: var(--primary);
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 16px;
      margin-bottom: 16px;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.04);
    }

    .row-between {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 12px;
    }

    input[type="date"],
    input[type="text"],
    select {
      padding: 9px 12px;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 0.95rem;
    }

    .btn {
      padding: 10px 14px;
      border: none;
      border-radius: 8px;
      font-weight: 600;
      cursor: pointer;
      font-size: 0.9rem;
    }

    .btn-primary {
      background: var(--primary);
      color: white;
      width: 100%;
      margin-top: 12px;
      font-size: 1rem;
      padding: 12px;
    }

    .btn-outline {
      background: #eff6ff;
      color: var(--primary);
      border: 1px solid #bfdbfe;
    }

    .student-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 0;
      border-bottom: 1px solid var(--border);
      gap: 8px;
    }

    .student-row:last-child {
      border-bottom: none;
    }

    .student-name {
      font-size: 0.95rem;
      font-weight: 500;
    }

    .status-group {
      display: flex;
      gap: 4px;
    }

    .status-btn {
      padding: 6px 9px;
      border: 1px solid var(--border);
      background: #f1f5f9;
      border-radius: 6px;
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
    }

    .status-btn.active[data-status="present"] {
      background: var(--present);
      color: white;
      border-color: var(--present);
    }

    .status-btn.active[data-status="late"] {
      background: var(--late);
      color: white;
      border-color: var(--late);
    }

    .status-btn.active[data-status="leave"] {
      background: var(--leave);
      color: white;
      border-color: var(--leave);
    }

    .status-btn.active[data-status="absent"] {
      background: var(--absent);
      color: white;
      border-color: var(--absent);
    }

    .task-check {
      padding: 6px 12px;
      border-radius: 20px;
      border: 1px solid var(--border);
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
    }

    .task-check.done {
      background: #dcfce7;
      color: #166534;
      border-color: #86efac;
    }

    .task-check.pending {
      background: #fee2e2;
      color: #991b1b;
      border-color: #fca5a5;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.88rem;
