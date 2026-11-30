# PanelBuilder

## App presentation

PanelBuilder is a web app for laboratory teams that work with genetic testing panels. It brings external panels, gene–disease evidence, and laboratory-maintained panels into one place. Teams can build their own panels, use an external panel as a starting point, and review changes to the original source over time.

## Main features

### Find panels and evidence

Open **Panels** to search by panel name, gene symbol, disease, or Human Phenotype Ontology (HPO) term. Filter results by source or, when searching by gene, by confidence level. Open a result to see its genes, short tandem repeats (STRs), phenotypes, and source details where available. The search page also includes views for GenCC evidence and Orphanet epidemiology.

### Build or copy a laboratory panel

Open **Laboratory Panels** and choose **Create panel** to enter panel details, genes, and STRs. To start with an existing panel, choose **Copy panels**, select an external panel, and choose the entries to carry over. You can customize the panel name, disease information, and selected entries before saving the copy.

### Review changes and browse version history

Use **Modify** to propose edits to a laboratory panel and **Review changes** to approve or reject a request. Approval creates a new version. Open a panel and select **View versions** to inspect the genes, STRs, and panel details saved in an earlier version.

## How update tracking works for copied panels

When you copy an external panel, PanelBuilder saves a snapshot of the full source panel. It uses that snapshot to detect changes in later source versions, even if you copied only some of the genes or STRs.

### 1. Refresh the external catalogue

Open **Pending Updates** to check one source or choose **Run all updates**. Review the proposed catalogue changes and approve or reject them. Approved catalogue changes become available for comparison with the source snapshot saved for your laboratory copy.

### 2. Check your laboratory copy

Open **Laboratory Panels**, find the copied panel, and choose **Check updates**. If updates are available, choose **View updates** to see differences in source metadata, genes, and STRs, along with the proposed changes to your laboratory panel.

### 3. Select and review changes

Choose the gene or STR additions, removals, or edits you want to apply. For example, you can select a newly added gene and keep your laboratory’s existing confidence level for another gene. Choose **Submit laboratory change request**, then open **Review changes** to approve or reject the request. Approval applies the selected changes and creates a new laboratory panel version.

### 4. Save the latest source snapshot

Once pending laboratory requests are resolved, return to the report and choose **Mark source updates as reviewed**. PanelBuilder saves the current source snapshot for the next comparison. Differences you skipped stay out of future reports unless the source changes again. If you want to skip every proposed change, you can mark the report as reviewed directly.
