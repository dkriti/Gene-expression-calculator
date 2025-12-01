<b><header> Differentially Expressed Gene Calculator </header></b>

A simple, client-side web tool to quickly calculate the number of significantly differentially expressed (DE) genes from a CSV file.
</n>

<b> Features </b>

  - Privacy-Focused: All processing happens in your browser. No data is uploaded to any server.
  - Instant Calculation: immediately counts up-regulated and down-regulated genes.
  - Responsive UI: Clean interface built with Tailwind CSS.


<b> Usage </b>

1. Open the Tool:
  - Simply double-click the de_calculator.html file to open it in your web browser (Chrome, Firefox, Safari, Edge).
  - Or access the hosted version if you have deployed it to GitHub Pages.

2. Upload Data:
  - Click "Upload CSV File".
  - Select your gene expression CSV file (e.g., Volcano_T6_L_vs_T0_L_sch.csv).

3. View Results:
  - The tool will automatically parse the file and display:
      Total Significant Genes
        Up-Regulated Count (log2FoldChange > 0)
        Down-Regulated Count (log2FoldChange < 0)


<b> Input File Format </b>

  - The tool expects a standard CSV file containing at least these two columns (headers are case-sensitive):
      log2FoldChange (Numeric)
      padj (Numeric - Adjusted P-value)

  Example: 

  gene_id,log2FoldChange,pvalue,padj
  gene_1,2.5,0.001,0.004
  gene_2,-1.2,0.02,0.04


<b> Calculation Logic </b>

  A gene is considered Significant if it meets both criteria:
    - Adjusted P-value (padj) < 0.05
    - Absolute Log2 Fold Change (|log2FC|) > 0
