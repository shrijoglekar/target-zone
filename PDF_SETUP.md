# PDF Export Setup Instructions

## Issue
Windows PowerShell execution policy is preventing npm from installing packages.

## Solution Options

### Option 1: Use Command Prompt (Easiest)
1. Open **Command Prompt** (cmd.exe) - NOT PowerShell
2. Navigate to project:
   ```cmd
   cd "d:\AntiGravity Projeect\tagging tool"
   ```
3. Install dependencies:
   ```cmd
   npm install jspdf html2canvas
   ```

### Option 2: Fix PowerShell Policy
1. Open **PowerShell as Administrator**
2. Run:
   ```powershell
   Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```
3. Then install:
   ```powershell
   npm install jspdf html2canvas
   ```

## After Installation

1. Open `src/components/PDFExport.tsx`
2. Uncomment the import lines at the top:
   ```typescript
   import jsPDF from 'jspdf'
   import html2canvas from 'html2canvas'
   ```
3. Uncomment the PDF generation code in the `handleExportPDF` function
4. Remove or comment out the alert message
5. Rebuild: `npm run build`

## What You'll Get

Once enabled, the PDF export will include:
- **Cover Page**: Opposition name, date, corner count
- **Heatmap**: Visual zone distribution
- **Statistics**: Detailed breakdown by zone, taker, delivery type
- **Professional formatting**: Ready to share with coaches

## Current Status

✅ JSON Export/Import - **Working Now**
⏳ PDF Export - **Waiting for dependencies**

The PDF export button is already in the Analysis view, it just needs the libraries installed to function.
