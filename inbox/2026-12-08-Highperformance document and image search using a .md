---
interest: medium
link: https://aws.amazon.com/blogs/machine-learning/high-performance-document-and-image-search-using-a-multi-tiered-cache-with-amazon-bedrock-agentcore-and-amazon-elasticache/
next_step: skim
priority: high
slack_ts: '1796726435.184529'
source: AWS Blog
status: unread
title: High-performance document and image search using a multi-tiered cache with
  Amazon Bedrock AgentCore and Amazon ElastiCache
---
# High-performance document and image search using a multi-tiered cache with Amazon Bedrock AgentCore and Amazon ElastiCache
> 原文: [https://aws.amazon.com/blogs/machine-learning/high-performance-document-and-image-search-using-a-multi-tiered-cache-with-amazon-bedrock-agentcore-and-amazon-elasticache/](https://aws.amazon.com/blogs/machine-learning/high-performance-document-and-image-search-using-a-multi-tiered-cache-with-amazon-bedrock-agentcore-and-amazon-elasticache/)

Conversational document agents re-download, re-extract, and re-invoke vision models on every follow-up question, even when the document has not changed. This post builds a multi-tiered cache on Amazon Bedrock AgentCore and Amazon ElastiCache that processes each document once and serves every follow-up turn from cache at sub-millisecond latency.
