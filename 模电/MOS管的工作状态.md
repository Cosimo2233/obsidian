依据棚源电压、漏源电压和阈值电压的关系来判断 MOS 管的工作状态。
## 对于 NMOS 管，首先必须满足 $V_{\mathrm{DS}}>0$ ，然后：
\begin{itemize}
\item[a．] $V_{G S}<V_{T N}$ 时，MOS 管处于截止区；
\item[b．] $V_{\mathrm{DS}} \geqslant V_{\mathrm{GS}}-V_{\mathrm{TN}}>0$ 时，MOS 管工作于恒流区；
\item[c．] $V_{\mathrm{GS}}>V_{\mathrm{TN}}$ 且 $V_{\mathrm{DS}}<V_{\mathrm{GS}}-V_{\mathrm{TN}}$ 时，MOS 管工作于可变电阻区；
\item[d．] $V_{\mathrm{DS}}=V_{\mathrm{GS}}-V_{\mathrm{TN}}$ 时，MOS 管处于夹断点。
\end{itemize}

如果 $V_{\mathrm{DS}}<0$ ，则漏极与衬底间的 PN 结正向偏置，漏极电流经衬底电极流出（不再流经沟道），MOS 管失效。

## 对于 PMOS 管，首先必须满足 $V_{\mathrm{DS}}<0$ ，然后：
\begin{itemize}
\item[a．] $V_{G S}>V_{T P}$ 时，MOS 管处于截止区；
\item[b．] $V_{\mathrm{DS}} \leqslant V_{\mathrm{GS}}-V_{\mathrm{TP}}<0$ 时，MOS 管工作于恒流区；
\item[c．] $V_{\mathrm{GS}}<V_{\mathrm{TP}}$ 且 $V_{\mathrm{DS}}>V_{\mathrm{GS}}-V_{\mathrm{TP}}$ 时，MOS 管工作于可变电阻区；
\end{itemize}

4 场效应三极管及其放大电路 →
77
\begin{itemize}
\item[d．] $V_{\mathrm{DS}}=V_{\mathrm{GS}}-V_{\mathrm{TP}}$ 时，MOS 管处于夹断点。
\end{itemize}

如果 $V_{\mathrm{DS}}>0$ ，则漏极与衬底间的PN结正向偏置，漏极电流不再流经沟道，MOS 管失效。