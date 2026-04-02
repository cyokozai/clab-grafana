# Network Architecture

## eBGP Laboratory Topology

この図はContainerlabでデプロイされたノード、リンク、およびアドレッシングを示しています。

```mermaid
flowchart TD
    %% --- Styles ---
    classDef router fill:#f9f,stroke:#333,stroke-width:2px,color:black;
    classDef monitor fill:#ccf,stroke:#333,stroke-width:1px,color:black;

    %% --- Monitoring Stack ---
    subgraph Monitoring_Stack [Monitoring & Observability]
        direction TB
        prom(Prometheus):::monitor
        graf(Grafana):::monitor
        cadv(cAdvisor):::monitor
        
        cadv -- "Metrics (Container)" --> prom
        prom -- "Query" --> graf
    end

    %% --- BGP Fabric ---
    subgraph BGP_Fabric [eBGP Network Topology]
        direction TB
        
        %% Nodes
        r1("<b>R1</b><br/>AS: 65001<br/>RID: 1.1.1.1"):::router
        r2("<b>R2</b><br/>AS: 65002<br/>RID: 2.2.2.2"):::router
        r3("<b>R3</b><br/>AS: 65003<br/>RID: 3.3.3.3"):::router

        %% Links & Addressing
        
        %% Link: R1 <-> R2 (Link 1)
        r1 -- "eth1: .1<br/><b>10.0.1.0/24</b><br/>eth1: .2" --- r2
        
        %% Link: R1 <-> R2 (Link 2)
        r1 -- "eth2: .1<br/><b>192.168.1.0/30</b><br/>eth2: .2" --- r2

        %% Link: R2 <-> R3
        r2 -- "eth3: .1<br/><b>192.168.2.0/30</b><br/>eth2: .2" --- r3

        %% Link: R3 <-> R1
        r3 -- "eth1: .2<br/><b>192.168.3.0/30</b><br/>eth3: .1" --- r1
    end

    %% --- Cross Stack Connections ---
    r1 -. "Exp: 9273" .-> prom
    r2 -. "Exp: 9273" .-> prom
    r3 -. "Exp: 9273" .-> prom

    %% Link Styling
    linkStyle default stroke-width:2px,fill:none,stroke:gray;

## Settings

- Grafana

`http://prometheus:9090` を設定する
