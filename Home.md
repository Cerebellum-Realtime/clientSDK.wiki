# Cerebellum SDK Documentation

## Introduction

The Cerebellum SDK is a powerful library that simplifies real-time communication in web applications. Built as an abstraction over socket.io, it provides enhanced capabilities for message handling, presence management, and channel-based communication. Key features include:

- Easy WebSocket connection management
- Secure authentication flows
- Channel-based messaging
- Presence management for user status tracking
- Historical message retrieval
- Full TypeScript support
- Ready-to-use React hooks for streamlined development

This SDK is designed to help developers quickly implement robust real-time features in their applications without dealing with the complexities of WebSocket management and real-time data synchronization. Built to integrate seamlessly with popular JavaScript frameworks like React, it provides a simple and intuitive API for building real-time applications.

Once you have built your application, and ready to deploy it in production, check out the Cerebellum CLI to easily deploy the infrastructure needed to horisontally scale your application. All without having to worry about the underlying infrastructure.

## Table of Contents

- [Cerebellum SDK Documentation](#cerebellum-sdk-documentation)
    - [Introduction](#introduction)
    - [Table of Contents](#table-of-contents)
    - [Installation](#installation)
    - [Local Development Setup](#local-development-setup)
    - [Getting Started](#getting-started)
    - [React](#react)
      - [Step 1: Create a Configuration File](#step-1-create-a-configuration-file)
      - [Step 2. Setup the Cerebellum Provider](#step-2-setup-the-cerebellum-provider)
    - [React Hooks](#react-hooks)
      - [`useChannel`](#usechannel)
      - [`usePresence`](#usepresence)
    - [Cerebellum Options](#cerebellum-options)
      - [`autoConnect`](#autoconnect)
      - [`API_KEY`](#api_key)
      - [`authRoute`](#authroute)
      - [`reconnection`](#reconnection)
      - [`reconnectionAttempts`](#reconnectionattempts)
      - [`reconnectionDelay`](#reconnectiondelay)
      - [`reconnectionDelayMax`](#reconnectiondelaymax)
      - [`timeout`](#timeout)
    - [Properties](#properties)
      - [`socketId`](#socketid)
    - [Methods](#methods)
      - [General Methods](#general-methods)
        - [`on`](#on)
        - [`off`](#off)
        - [`connect`](#connect)
        - [`disconnect`](#disconnect)
        - [`createToken`](#createtoken)
        - [`auth`](#auth)
        - [`setToken`](#settoken)
        - [`getSocket`](#getsocket)
        - [`authErrorCallback`](#autherrorcallback)
      - [Channel Methods](#channel-methods)
        - [`subscribeChannel`](#subscribechannel)
        - [`unsubscribeChannel`](#unsubscribechannel)
        - [`getPastMessages`](#getpastmessages)
      - [Presence Methods](#presence-methods)
        - [`enterPresenceSet`](#enterpresenceset)
        - [`leavePresenceSet`](#leavepresenceset)
        - [`getPresenceSetMembers`](#getpresencesetmembers)
        - [`subscribeToPresenceJoins`](#subscribetopresencejoins)
        - [`subscribeToPresenceUpdates`](#subscribetopresenceupdates)
        - [`subscribeToPresenceLeaves`](#subscribetopresenceleaves)
        - [`unsubscribeFromPresenceJoins`](#unsubscribefrompresencejoins)
        - [`unsubscribeFromPresenceUpdates`](#unsubscribefrompresenceupdates)
        - [`unsubscribeFromPresenceLeaves`](#unsubscribefrompresenceleaves)
